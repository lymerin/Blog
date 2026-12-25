---
title: '消掉重复的 process Span：OpenTelemetry Spring Rabbit PR #19732 复盘'
description: '按时间线复盘 OpenTelemetry PR #19732 从 18 个文件演进到 26 个文件的完整过程：第一版直觉方案为何被推翻、重构引出的连锁问题、老版本字节码兼容与最终收口。'
pubDate: 2026-10-01T11:26:38+08:00
category: open-source
tags:
  - OpenTelemetry
  - Java Agent
  - Spring Rabbit
  - RabbitMQ
  - Code Review
  - 版本兼容
draft: false
postType: metaOnly
cover: '../../assets/covers/opentelemetry-pr19732-light.png'
---

这是我到目前为止改得最折腾的一次开源 PR。

问题本身其实很好复现（[Issue #19588](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/19588)）：Spring 用 `@RabbitListener` 消费消息时，一条消息会打出两个 `process` Span，处理耗时也被记了两遍。刚定位到两套插桩各自打点的时候，我以为顺手关掉其中一层就能收工了。

真正推进起来才发现完全不是那么回事。从 8 月 20 日推上第一版（18 个文件），到 9 月 2 日正式合入（26 个文件），方案前后推翻重构了好几轮——**每一次改动修掉一个边界，又把藏在后面的下一层问题顶了出来。**

下面按 [PR #19732](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732) 实际推进的时间顺序，把从第一版直觉方案到最终收口的完整演进链条理一遍。

## 起点：同一个 `@RabbitListener`，两种容器打出两套结果

这个问题同时牵扯到 RabbitMQ 和 Spring Rabbit 两套插桩。

同样的监听器，换一种容器实现，打出来的 Span 归属就完全不一样。先看修复前两种容器的行为差异：

| Listener 容器 | 执行路径 | 修复前的行为 |
| --- | --- | --- |
| **Simple 容器** | 分发线程只把消息塞进队列，另一条线程执行 listener | 切线程导致抑制失效，**打出两份 `process`** |
| **Direct 容器** | 同一线程直接调起 listener | 外层 RabbitMQ 抑制了内层，**Spring 那层被吞掉** |

<figure class="not-prose" style="margin:1.75em 0;">
<figcaption style="margin:0 0 .75rem; text-align:left; color:hsl(var(--muted-foreground)); font-size:.8125rem; line-height:1.7;">图 1 · Simple Container 中，两段不同的工作都被标成了 process</figcaption>
<div tabindex="0" role="region" aria-label="图 1 · Spring Rabbit 重复 process 遥测路径" style="overflow-x:auto; max-width:100%; border-radius:16px; padding:8px 0; background:hsl(var(--background));">
<svg class="otel-flow" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="otel19732-path-title otel19732-path-desc" viewBox="0 0 640 558" style="display:block; width:100%; min-width:520px; height:auto; font-family:var(--font-sans); --flow-node:light-dark(#e8f3fc,#142b3e); --flow-condition:light-dark(#f4f9fe,#102333); --flow-ink:light-dark(#235e89,#c0def4); --flow-border:light-dark(#d0e0ed,#355167); --flow-line:light-dark(#8e959d,#8295a6); --flow-warn:light-dark(#fff3d7,#352918); --flow-warn-ink:light-dark(#8b5b22,#f3ce8d); --flow-warn-border:light-dark(#e8c98e,#80663a);">
<title id="otel19732-path-title">Spring Rabbit 重复 process 遥测路径</title>
<desc id="otel19732-path-desc">修复前，Simple Container 的 RabbitMQ 分发线程把消息放进队列，这段回调产生 RabbitMQ process 遥测。Spring listener 线程取出消息并执行用户代码，又产生 Spring process 遥测。示意是执行路径，不表示 Span 的父子关系。</desc>
<defs><marker id="otel19732-path-arrow" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M2 2 L6 5 L2 8" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<path d="M200 104 V146 M200 224 V266 M200 324 V372 M200 446 V478" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" marker-end="url(#otel19732-path-arrow)"/>
<path d="M350 185 H384 M350 409 H384" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" stroke-dasharray="4 5" marker-end="url(#otel19732-path-arrow)"/>
<rect x="50" y="30" width="300" height="74" rx="20" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="200" y="61" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">RabbitMQ dispatch thread</text>
<text x="200" y="87" text-anchor="middle" fill="var(--flow-ink)" font-size="13">TracedDelegatingConsumer</text>
<rect x="50" y="148" width="300" height="76" rx="20" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="200" y="181" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">handleDelivery()</text>
<text x="200" y="206" text-anchor="middle" fill="var(--flow-ink)" font-size="13">Spring consumer 把消息放进队列</text>
<rect x="386" y="148" width="234" height="76" rx="18" fill="var(--flow-warn)" stroke="var(--flow-warn-border)"/>
<text x="503" y="181" text-anchor="middle" fill="var(--flow-warn-ink)" font-size="15" font-weight="500">RabbitMQ process</text>
<text x="503" y="206" text-anchor="middle" fill="var(--flow-warn-ink)" font-size="12.5">Span + duration</text>
<rect x="80" y="268" width="240" height="56" rx="18" fill="var(--flow-condition)" stroke="var(--flow-border)" stroke-dasharray="3 4"/>
<text x="200" y="302" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">BlockingQueue</text>
<text x="332" y="303" fill="var(--flow-ink)" font-size="13" opacity=".8">线程切换</text>
<rect x="50" y="374" width="300" height="72" rx="20" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="200" y="405" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">Spring listener thread</text>
<text x="200" y="430" text-anchor="middle" fill="var(--flow-ink)" font-size="13">invokeListener() → 用户代码</text>
<rect x="386" y="374" width="234" height="72" rx="18" fill="var(--flow-warn)" stroke="var(--flow-warn-border)"/>
<text x="503" y="405" text-anchor="middle" fill="var(--flow-warn-ink)" font-size="15" font-weight="500">Spring Rabbit process</text>
<text x="503" y="430" text-anchor="middle" fill="var(--flow-warn-ink)" font-size="12.5">Span + duration</text>
<rect x="50" y="480" width="300" height="56" rx="18" fill="var(--flow-condition)" stroke="var(--flow-border)"/>
<text x="200" y="514" text-anchor="middle" fill="var(--flow-ink)" font-size="15">同一次消息处理，留下两份 process 遥测</text>
</svg>
</div>
<div style="margin-top:.5rem; text-align:center; color:hsl(var(--muted-foreground)); font-size:.75rem; line-height:1.7;">修复前的执行路径示意，不是 Span 父子关系图。小屏可在图内左右滑动。</div>
</figure>

既然问题出在两套插桩各干各的，我定下的初始目标很直接：把 Spring 接管的单条消息消费统一交给 Spring 记录一次；原生 `basicConsume`、consumer batch 和 `RabbitTemplate.receive` 继续留给 RabbitMQ。

## 第一版直觉方案（8.20）：能跑通，但三个核心假设全被打回

8 月 20 日提交第一版（18 个文件）时，我的思路偏“防御性最小改动”——尽量不碰既有约定，自己补齐胶水代码：

1. **跨模块传开关**：建了个 bootstrap 共享模块，在 `ThreadLocal` 里放深度计数器（depth counter），怕注册 consumer 的调用会嵌套。
2. **保住旧指标 scope**：关掉 RabbitMQ 的 `process` Span 后，消费计数也会跟着没了。我专门新建了 `RabbitDeliveryMetrics`，手动驱动 extractor 和 `OperationListener`，好让指标留在原来的 `rabbitmq-2.7` scope。
3. **过滤 batch 监听器**：注册时按 listener 类是不是 `BatchMessageListener` 来决定是否把控制权交给 Spring；同时保守留着 `TracedDelegatingConsumer` 原有的 3 参构造函数。

第二天（8 月 21 日）`trask` 进来 review，先提醒删掉了唯一调用处已迁走的旧构造函数（[review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3831916543)），紧接着连抛三条架构级意见，直接把第一版三个核心设计全部推翻：

### 1. 开关没必要上计数器，仓库本来就有现成写法

[trask 指出](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3833600069)：`BlockingQueueConsumer` 和 `DirectMessageListenerContainer` 的注册路径各自独立，根本没有嵌套。仓库里的 Kafka 和 Spring Scheduling 插桩都是直接“存旧布尔值 → 关开关 → 退出恢复”。

改完后的共享开关类只剩 24 行：

```java title="RabbitMqConsumerProcessTracing.java"
private static final ThreadLocal<Boolean> wrappingEnabled = ThreadLocal.withInitial(() -> true);

public static boolean setWrappingEnabled(boolean enabled) {
  boolean previous = wrappingEnabled.get();
  wrappingEnabled.set(enabled);
  return previous;
}
```

Spring 这边在注册方法入口关掉开关，退出时按 `previous` 无条件恢复：

```java title="BlockingQueueConsumerInstrumentation.java" {4-6,11}
@Advice.OnMethodEnter(suppress = Throwable.class, inline = false)
public static boolean onEnter(@Advice.This BlockingQueueConsumer consumer) {
  boolean previous = isWrappingEnabled();
  if (SpringRabbitListenerUtil.isSpringListenerConsumer(consumer)) {
    setWrappingEnabled(false);
  }
  return previous;
}

@Advice.OnMethodExit(onThrowable = Throwable.class, suppress = Throwable.class, inline = false)
public static void onExit(@Advice.Enter boolean previous) {
  setWrappingEnabled(previous);
}
```

### 2. 手写 `RabbitDeliveryMetrics` 行不通，得迁进 Spring 的 `Instrumenter`

[另一条 review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3833600076) 更关键：全仓库没有生产代码在 `Instrumenter` 外面裸奔驱动 `OperationListener`。自己手动记指标，等于把 scope、版本、schema URL、全局 customizer 和异常解包全揽回自己手里；更麻烦的是，它在 Spring 的 `process` Span 启动前就拿到了外部上下文，**连指标的 exemplar 都关联不到这条 Span 上。**

最终照着 `spring-kafka` 的先例，删掉了 `RabbitDeliveryMetrics`，直接把消费计数挂进 Spring Rabbit 自己的 `Instrumenter`：

```java title="SpringRabbitSingletons.java" ins={2}
.addOperationMetrics(MessagingProcessMetrics.get())
.addOperationMetrics(MessagingConsumerMetrics.getConsumedMessages());
```

顺带从 `invokeListener(Channel, Object)` 的第 0 个参数里把 `Channel` 塞进 `SpringRabbitRequest`，补回了原本 RabbitMQ 侧能拿到的服务器属性。

### 3. 实际上，Listener 类型和收到的消息形态经常对不上

第三条直接戳穿了批处理判断（[review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3833600064)）：不管是工厂设 `setBatchListener(true)` 还是注解写 `@RabbitListener(batch = "true")`，都不会自动打开 `consumerBatchEnabled`。普通投递进来照样是单条 `Message`。

于是出现口径打架：Spring 按“实际收到 `Message`”开了 Span，注册时我却按“它是 batch listener”没关掉 RabbitMQ——Simple 容器重复 Span 又回来了，Direct 容器则反过来把 Spring Span 吞掉。同时 `trask` 还留了两个硬约束：`isConsumerBatchEnabled()` 要到 2.2.4 才有（但模块支持从 1.0.0 起步），且 producer-created batch 是投递时才拆包的，注册阶段根本看不见。

## 推倒重构后的连锁反应（8.22–8.26）：每补一处，又顶出下一层暗坑

按上面三条把 v2 重构完推上去后，最有意思的部分开始了——**这三个改动本身，又连续把藏在下面的三层问题顶了出来。**

### 连锁 1：指标 scope 分歧（8.22）

刚把消费计数迁进 Spring 的 `Instrumenter`，[Copilot 就提了反对意见](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3836045259)：这让 Spring listener 路径上的 `messaging.client.consumed.messages` 从 `rabbitmq-2.7` 变成了 `spring-rabbit-1.0`，违背了 PR 最早“保持 RabbitMQ scope”的说明。

把两边的理由摊开比了一下：保留旧 scope 就会退回到手搓指标生命周期、exemplar 依然断链；而 `spring-kafka` 的先例本身就是让指标跟着实际负责处理的 `Instrumenter` 走。所以这里没有回退，而是直接更新了 PR 契约和断言测试，明确这一路指标迁到 Spring scope。

### 连锁 2：归属一迁，暴露了旧代码 `body.size` 恒为 0（8.25）

也正是因为遥测归属切到了 Spring，用户 [leonard2901](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#issuecomment-5414756155) 拿自己的真实应用测完分支后反馈：重复 Span 没了，但 `messaging.message.body.size` 一直是 `0`。

翻源码一看，实际上 RabbitMQ 侧本来就是读 `body.length`，只是 Spring 侧老代码一直在读消息头里的 `contentLength`——发布方不手动填，收到的消息就一直是 `0`。当晚顺手改成直接读实际字节数组长度（batch 场景返回 `null`），并补了非空 payload 回归测试：

```diff lang="java" title="SpringRabbitMessageAttributesGetter.java"
  public Long getMessageBodySize(SpringRabbitRequest request) {
+   if (request.isBatch()) {
+     return null;
+   }
-   return request.getMessage().getMessageProperties().getContentLength();
+   byte[] body = request.getMessage().getBody();
+   return body == null ? null : (long) body.length;
  }
```

### 连锁 3：改判 `consumerBatchEnabled` 后，把 producer batch 遥测弄丢了（8.26）

为了绕开 2.2.4 以下没有 `isConsumerBatchEnabled()` 的限制，我改用 `VirtualField` 拦截 `setConsumerBatchEnabled` 来记开关。

刚推上去没多久，[Copilot 又抓出一条真 Bug](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3866530366)：就算 `consumerBatchEnabled` 为 `false`，producer 端打包过来的 batch 照样会把一次投递拆成 `List<Message>` 塞进 `invokeListener`——RabbitMQ 被我按开关关掉了，Spring 那边又只认单条 `Message`，结果整条路径的遥测直接归零。

于是立刻把 Spring 入口的 Advice 扩成同时接住 `Message` 和非空 `List<Message>`，在 `SpringRabbitRequest` 里补上 `batchMessageCount`。到这里，整张遥测归属图才真正严丝合缝地闭环：

<figure class="not-prose" style="margin:1.75em 0;">
<figcaption style="margin:0 0 .75rem; text-align:left; color:hsl(var(--muted-foreground)); font-size:.8125rem; line-height:1.7;">图 2 · 最终方案明确了 process 遥测的归属，而不是全局关闭 RabbitMQ</figcaption>
<div tabindex="0" role="region" aria-label="图 2 · 最终遥测归属" style="overflow-x:auto; max-width:100%; border-radius:16px; padding:8px 0; background:hsl(var(--background));">
<svg class="otel-flow" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="otel19732-owner-title otel19732-owner-desc" viewBox="0 0 640 408" style="display:block; width:100%; min-width:520px; height:auto; font-family:var(--font-sans); --flow-node:light-dark(#e8f3fc,#142b3e); --flow-condition:light-dark(#f4f9fe,#102333); --flow-ink:light-dark(#235e89,#c0def4); --flow-border:light-dark(#d0e0ed,#355167); --flow-line:light-dark(#8e959d,#8295a6); --flow-success:light-dark(#e5f6eb,#152f26); --flow-success-ink:light-dark(#286447,#a9debf); --flow-success-border:light-dark(#afd3bc,#426c57);">
<title id="otel19732-owner-title">最终遥测归属</title>
<desc id="otel19732-owner-desc">Spring 接管的 listener 路径由 Spring Rabbit Instrumenter 记录 process Span、duration 和 consumed-message 指标，RabbitMQ 不重复记录 process 遥测。原生 basicConsume、consumer-batch 和 RabbitTemplate.receive 的相关 process 路径保留 RabbitMQ instrumentation。生产端 batch 的处理仍归 Spring，不能仅凭 listener 类型分组。</desc>
<defs><marker id="otel19732-owner-arrow" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M2 2 L6 5 L2 8" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<path d="M160 112 V150 M480 112 V150 M160 224 V264 M480 224 V264" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" marker-end="url(#otel19732-owner-arrow)"/>
<rect x="20" y="22" width="280" height="90" rx="20" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="160" y="54" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">Spring 接管的 listener 处理</text>
<text x="160" y="80" text-anchor="middle" fill="var(--flow-ink)" font-size="13">单条消息 / producer batch</text>
<text x="160" y="100" text-anchor="middle" fill="var(--flow-ink)" font-size="12" opacity=".8">Simple 与 Direct 使用一致的归属</text>
<rect x="340" y="22" width="280" height="90" rx="20" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="480" y="54" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">保留 RabbitMQ 的相关路径</text>
<text x="480" y="80" text-anchor="middle" fill="var(--flow-ink)" font-size="13">raw basicConsume / consumer batch</text>
<text x="480" y="100" text-anchor="middle" fill="var(--flow-ink)" font-size="12" opacity=".8">以及 RabbitTemplate.receive</text>
<rect x="20" y="152" width="280" height="72" rx="20" fill="var(--flow-condition)" stroke="var(--flow-border)"/>
<text x="160" y="184" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">Spring Rabbit Instrumenter</text>
<text x="160" y="209" text-anchor="middle" fill="var(--flow-ink)" font-size="12.5">spring-rabbit-1.0 scope</text>
<rect x="340" y="152" width="280" height="72" rx="20" fill="var(--flow-condition)" stroke="var(--flow-border)"/>
<text x="480" y="184" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">RabbitMQ instrumentation</text>
<text x="480" y="209" text-anchor="middle" fill="var(--flow-ink)" font-size="12.5">rabbitmq-2.7 scope</text>
<rect x="20" y="266" width="280" height="114" rx="20" fill="var(--flow-success)" stroke="var(--flow-success-border)"/>
<text x="160" y="297" text-anchor="middle" fill="var(--flow-success-ink)" font-size="16" font-weight="500">由 Spring 记录一次</text>
<text x="160" y="323" text-anchor="middle" fill="var(--flow-success-ink)" font-size="13">process Span + duration</text>
<text x="160" y="347" text-anchor="middle" fill="var(--flow-success-ink)" font-size="13">consumed-message 指标</text>
<text x="160" y="368" text-anchor="middle" fill="var(--flow-success-ink)" font-size="12" opacity=".8">不再手动拼接 metrics 生命周期</text>
<rect x="340" y="266" width="280" height="114" rx="20" fill="var(--flow-success)" stroke="var(--flow-success-border)"/>
<text x="480" y="306" text-anchor="middle" fill="var(--flow-success-ink)" font-size="16" font-weight="500">保留原有相关 process 遥测</text>
<text x="480" y="334" text-anchor="middle" fill="var(--flow-success-ink)" font-size="13">不因修复 Spring 重复问题</text>
<text x="480" y="358" text-anchor="middle" fill="var(--flow-success-ink)" font-size="13">把其他 RabbitMQ 路径一起关掉</text>
</svg>
</div>
<div style="margin-top:.5rem; text-align:center; color:hsl(var(--muted-foreground)); font-size:.75rem; line-height:1.7;">归属示意；duration 和 consumed-message 指标按相应 messaging semconv 配置启用。</div>
</figure>

（中间 8 月 26 日还顺手修掉了 Copilot 挑出的两处仓库规范细节：测试代码里不放 `@Nullable`，以及 `static final VirtualField` 改成大写下划线命名。）

## 最后两道防线（8.22–9.02）：测试时序、老版本挂载点与网络属性收口

主干归属理顺之后，剩下的时间基本全花在两类很容易被忽略的“静默隐患”上：异步测试和老版本字节码兼容。

### 异步初始化污染断言（8.22）

新补容器测试时最初是 `container.start()` 后立刻 `clearData()`。但 consumer 注册是异步的，队列声明、`basic.qos` 和 `basic.consume` 三条启动 trace 会晚一步冒出来，污染后面的精确断言。按 [Copilot 的 review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3836045254) 改成先等齐这 3 条已知 trace 再清空：

```diff lang="java" title="SpringRabbitMqTest.java"
  container.start();
+ testing.waitForTraces(3);
  testing.clearData();
```

<figure class="not-prose" style="margin:1.75em 0;">
<figcaption style="margin:0 0 .75rem; text-align:left; color:hsl(var(--muted-foreground)); font-size:.8125rem; line-height:1.7;">图 3 · start() 返回了，不代表初始化遥测已经到齐</figcaption>
<div tabindex="0" role="region" aria-label="图 3 · 异步初始化测试的等待与清理顺序" style="overflow-x:auto; max-width:100%; border-radius:16px; padding:8px 0; background:hsl(var(--background));">
<svg class="otel-flow" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="otel19732-test-title otel19732-test-desc" viewBox="0 0 640 442" style="display:block; width:100%; min-width:520px; height:auto; font-family:var(--font-sans); --flow-node:light-dark(#e8f3fc,#142b3e); --flow-condition:light-dark(#f4f9fe,#102333); --flow-ink:light-dark(#235e89,#c0def4); --flow-border:light-dark(#d0e0ed,#355167); --flow-line:light-dark(#8e959d,#8295a6); --flow-warn:light-dark(#fff3d7,#352918); --flow-warn-ink:light-dark(#8b5b22,#f3ce8d); --flow-warn-border:light-dark(#e8c98e,#80663a); --flow-success:light-dark(#e5f6eb,#152f26); --flow-success-ink:light-dark(#286447,#a9debf); --flow-success-border:light-dark(#afd3bc,#426c57);">
<title id="otel19732-test-title">异步初始化测试的等待与清理顺序</title>
<desc id="otel19732-test-desc">左侧立即清空数据，随后到达的 startup Span 可能污染正式断言。右侧先等待本测试已知的 setup traces，然后清空数据，再发消息验证。图只解释这个异步边界，不表示等待可以消除所有测试不稳定因素。</desc>
<defs><marker id="otel19732-test-arrow" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M2 2 L6 5 L2 8" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<path d="M160 94 V130 M480 94 V130 M160 190 V226 M480 190 V226 M160 286 V326 M480 286 V326" fill="none" stroke="var(--flow-line)" stroke-width="1.2" stroke-linecap="round" marker-end="url(#otel19732-test-arrow)"/>
<text x="160" y="23" text-anchor="middle" fill="var(--flow-ink)" font-size="13" opacity=".8">最初的顺序</text>
<text x="480" y="23" text-anchor="middle" fill="var(--flow-ink)" font-size="13" opacity=".8">调整后的顺序</text>
<rect x="30" y="38" width="260" height="56" rx="18" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="160" y="72" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">container.start()</text>
<rect x="350" y="38" width="260" height="56" rx="18" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="480" y="72" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">container.start()</text>
<rect x="30" y="132" width="260" height="58" rx="18" fill="var(--flow-condition)" stroke="var(--flow-border)"/>
<text x="160" y="167" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">立即 clearData()</text>
<rect x="350" y="132" width="260" height="58" rx="18" fill="var(--flow-condition)" stroke="var(--flow-border)" stroke-dasharray="3 4"/>
<text x="480" y="167" text-anchor="middle" fill="var(--flow-ink)" font-size="15" font-weight="500">等待已知的 setup traces 到齐</text>
<rect x="30" y="228" width="260" height="58" rx="18" fill="var(--flow-condition)" stroke="var(--flow-border)" stroke-dasharray="3 4"/>
<text x="160" y="263" text-anchor="middle" fill="var(--flow-ink)" font-size="15" font-weight="500">异步 startup Span 稍后到达</text>
<rect x="350" y="228" width="260" height="58" rx="18" fill="var(--flow-node)" stroke="var(--flow-border)"/>
<text x="480" y="263" text-anchor="middle" fill="var(--flow-ink)" font-size="16" font-weight="500">再 clearData()</text>
<rect x="30" y="328" width="260" height="88" rx="20" fill="var(--flow-warn)" stroke="var(--flow-warn-border)"/>
<text x="160" y="363" text-anchor="middle" fill="var(--flow-warn-ink)" font-size="16" font-weight="500">正式断言可能混入初始化数据</text>
<text x="160" y="391" text-anchor="middle" fill="var(--flow-warn-ink)" font-size="13">出现偶发失败</text>
<rect x="350" y="328" width="260" height="88" rx="20" fill="var(--flow-success)" stroke="var(--flow-success-border)"/>
<text x="480" y="363" text-anchor="middle" fill="var(--flow-success-ink)" font-size="16" font-weight="500">再发消息，验证正式遥测</text>
<text x="480" y="391" text-anchor="middle" fill="var(--flow-success-ink)" font-size="13">先分清初始化与测试阶段</text>
</svg>
</div>
</figure>

### 两处老版本字节码挂载点静默失效（8.22 & 8.28）

写普通 Java 库时，调了老版本不存在的方法，编译期马上就报错了。但做 Java Agent 不一样，ByteBuddy 是按方法名挂 Advice 的——**实际上只要方法名在老版本里不存在，编译和当前版本单测照样全绿，到了老版本环境里只会静默不触发。**

前后两轮一共被抓出两处：

| 插桩目标 | 发现时间与老版本差异 | 最终拦截策略 |
| --- | --- | --- |
| `BlockingQueueConsumer` | 8.22：[自动 review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3836073980) 指出 `1.0.0` 没有 `consumeFromQueue` | 同时匹配无参 `start()` 与 `consumeFromQueue(String)` |
| `DirectMessageListenerContainer` | 8.28：[维护者 review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3883578967) 指出 `2.0.0–2.1.2` 不走 `consume()` | 统一拦 `doConsumeFromQueue`（1 参/2 参），并新增 `version20Test` 回归 |

### 合并前的最后一刀：补齐网络属性（9.01–9.02）

到 8 月 31 日，修改已经定型到 26 个文件。9 月 1 日，`laurit` 给出批准的同时提了个收尾建议（[review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3905022074)）：把新写的 `SpringRabbitServerAttributesGetter` 对齐仓库里现成的 `RabbitReceiveNetAttributesGetter`，改名并扩展为 `SpringRabbitNetAttributesGetter`，把 `network.peer.*` 属性也一并补出来。

补完这最后一处，PR `#19732` 在 9 月 2 日正式合入 `main`。

## 回头看这 13 天：真正沉淀下来的三件事

把从 18 个文件一路改到 26 个文件的记录翻完，感受最深的其实不是“学会了哪个类怎么写”，而是下面这三件事：

### 1. 进大仓库前，先翻翻“隔壁模块怎么写”

回头看第一版里我自己写的几处设计，最后几乎全换成了仓库里早就存在的写法：比如说 `depth counter` 换成了 Kafka 的保存与恢复，手写 `RabbitDeliveryMetrics` 换成了 `spring-kafka` 的 `Instrumenter` 挂载方式，单独的 `ServerAttributesGetter` 换成了对齐 `RabbitReceiveNetAttributesGetter` 的写法。

当时我以为是在“保守地少改动”，实际上是在自己造第二套规则。可以说，维护者能一眼挑出问题，往往不是因为算法多深，而是他们清楚整个项目一直怎么表达同一件事。

### 2. 所有权一交接，接手方的旧债全跟着冒出来了

把处理权从 RabbitMQ 切到 Spring 之后，接手方原本被盖住的短板就一件件露出来了：比如说少了 `Channel` 就拿不到服务器和网络属性，老代码读 `getContentLength()` 暴露出包大小恒为 `0`，关掉旧路径后又把 producer batch 的盲区炸了出来。

做跨模块交接，实际上很难只靠“看原来的重复没了”就收工——只有把接手方手里每一个字段、每一种输入形态都重头核对一遍，心里才能真正踏实。

### 3. Review 意见互相打架的时候，反而最考验自己的判断

这轮里 Copilot 其实立了大功，实打实帮我抓出了异步测试、Spring Rabbit `1.0.0` 挂载点和 producer batch 遥测丢失三个真问题；但在指标 scope 上，它给出了和 `trask` 完全相反的建议。

当维护者意见、自动 Review 评论和真实用户反馈同时摆在眼前时，其实没法谁语气肯定就照着谁改，得把每一条意见的前提、上下文和连锁代价摊开——比如说保留旧 scope 就会丢掉 exemplar 和统一生命周期——只有想清楚主线后才能做出好的决定。

## 相关链接

- [Issue #19588 · Spring Rabbit 重复 process 遥测](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/19588)
- [PR #19732 · 修复 Spring Rabbit listener 的重复 process 遥测](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732)
- [trask · 开关模式、Instrumenter 与 batch 判定的三条核心 Review](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3833600069)
- [leonard2901 · 真实应用复现 `body.size = 0`](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#issuecomment-5414756155)
- [Copilot · producer batch 遥测丢失](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3866530366)
- [laurit · 合并前对齐 `RabbitReceiveNetAttributesGetter`](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/19732#discussion_r3905022074)
- [合并版本的 SpringRabbitSingletons](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/0c16d7c125b42f310b8e40a82212d4b75b1ca6cd/instrumentation/spring/spring-rabbit-1.0/javaagent/src/main/java/io/opentelemetry/javaagent/instrumentation/spring/rabbit/v1_0/SpringRabbitSingletons.java)
- [合并版本的 Spring Rabbit 测试](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/0c16d7c125b42f310b8e40a82212d4b75b1ca6cd/instrumentation/spring/spring-rabbit-1.0/javaagent/src/test/java/io/opentelemetry/javaagent/instrumentation/spring/rabbit/v1_0/SpringRabbitMqTest.java)
