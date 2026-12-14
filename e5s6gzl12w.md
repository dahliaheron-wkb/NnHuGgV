<h1>契约测试：微服务之间的接口保障</h1>
<p>接口文档写得再漂亮，也挡不住字段被删。微服务之间真正需要保障的东西，不是“我们曾经对齐过”，而是“消费者今天依赖的字段、状态码、错误结构，提供者上线后仍然满足”。契约测试解决的就是这件事。</p>
<p>它不追求把整个系统跑起来，也不替代端到端测试。它把消费者对接口的期望固化成一份可验证的契约，让提供者在自己的测试里回放这些期望。接口坏没坏，在 CI 里就能看到，不必等到联调环境里互相甩锅。</p>
<h2>接口不是文档，是承诺</h2>
<p>微服务拆开之后，团队之间最常见的协作方式是一份接口文档。文档有它的价值，但它不是运行时的约束。字段类型改了、枚举值少了、错误码从 <code>400</code> 变成 <code>422</code>，文档可能没更新，消费者也可能没发现。真正被破坏的是消费者代码里的假设。</p>
<p>契约测试换了一个角度：不从提供者“我提供了什么”出发，而从消费者“我实际用了什么”出发。消费者测试里写下请求和期望响应，生成契约文件；提供者拿契约文件做验证，证明自己仍然满足这些期望。这样，接口承诺从口头约定变成了测试资产。</p>
<p>Pact 的文档把这种模式描述为消费者驱动契约：消费者定义它需要的交互，契约成为消费者与提供者之间的可执行协议。<a href="https://docs.pact.io/getting_started/how_pact_works">Pact：How Pact works</a></p>
<h2>微服务接口为什么会坏</h2>
<p>接口坏掉很少是因为有人故意破坏。更多时候是一次看起来无害的重构：把 <code>id</code> 从数字改成字符串，把 <code>total</code> 从整数改成分，把空数组改成 <code>null</code>，把成功响应的外层 <code>data</code> 去掉。提供者自己的单元测试全绿，消费者却在线上拿到解析错误。</p>
<p><br>https://rm.ijxzvm.cn/
<br>https://rm.axznbh.cn/
<br>https://rm.xzruck.cn/
<br>https://rm.oxzdpn.cn/
<br>https://rm.iisxzf.cn/
<br>https://vc.ijxzvm.cn/
<br>https://vc.axznbh.cn/
<br>https://vc.xzruck.cn/
<br>https://vc.oxzdpn.cn/
<br>https://vc.iisxzf.cn/
<br>https://zs.ijxzvm.cn/
<br>https://zs.axznbh.cn/
<br>https://zs.xzruck.cn/
<br>https://zs.oxzdpn.cn/
<br>https://zs.iisxzf.cn/
<br>https://di.ijxzvm.cn/
<br>https://di.axznbh.cn/
<br>https://di.xzruck.cn/
<br>https://di.oxzdpn.cn/
<br>https://di.iisxzf.cn/
<br>https://hy.ijxzvm.cn/
<br>https://hy.axznbh.cn/
<br>https://hy.xzruck.cn/
<br>https://hy.oxzdpn.cn/
<br>https://hy.iisxzf.cn/
<br>https://lo.ijxzvm.cn/
<br>https://lo.axznbh.cn/
<br>https://lo.xzruck.cn/
<br>https://lo.oxzdpn.cn/
<br>https://lo.iisxzf.cn/
<br>https://pe.ijxzvm.cn/
<br>https://pe.axznbh.cn/
<br>https://pe.xzruck.cn/
<br>https://pe.oxzdpn.cn/
<br>https://pe.iisxzf.cn/
<br>https://tu.ijxzvm.cn/
<br>https://tu.axznbh.cn/
<br>https://tu.xzruck.cn/
<br>https://tu.oxzdpn.cn/
<br>https://tu.iisxzf.cn/
<br>https://xk.ijxzvm.cn/
<br>https://xk.axznbh.cn/
<br>https://xk.xzruck.cn/
<br>https://xk.oxzdpn.cn/
<br>https://xk.iisxzf.cn/
<br>https://ba.ijxzvm.cn/
<br>https://ba.axznbh.cn/
<br>https://ba.xzruck.cn/
<br>https://ba.oxzdpn.cn/
<br>https://ba.iisxzf.cn/
<br>https://fq.ijxzvm.cn/
<br>https://fq.axznbh.cn/
<br>https://fq.xzruck.cn/
<br>https://fq.oxzdpn.cn/
<br>https://fq.iisxzf.cn/
<br>https://jg.ijxzvm.cn/
<br>https://jg.axznbh.cn/
<br>https://jg.xzruck.cn/
<br>https://jg.oxzdpn.cn/
<br>https://jg.iisxzf.cn/
<br>https://nw.ijxzvm.cn/
<br>https://nw.axznbh.cn/
<br>https://nw.xzruck.cn/
<br>https://nw.oxzdpn.cn/
<br>https://nw.iisxzf.cn/
<br>https://lw.ijxzvm.cn/
<br>https://lw.axznbh.cn/
<br>https://lw.xzruck.cn/
<br>https://lw.oxzdpn.cn/
<br>https://lw.iisxzf.cn/
<br>https://pm.ijxzvm.cn/
<br>https://pm.axznbh.cn/
<br>https://pm.xzruck.cn/
<br>https://pm.oxzdpn.cn/
<br>https://pm.iisxzf.cn/
<br>https://tc.ijxzvm.cn/
<br>https://tc.axznbh.cn/
<br>https://tc.xzruck.cn/
<br>https://tc.oxzdpn.cn/
<br>https://tc.iisxzf.cn/
<br>https://xs.ijxzvm.cn/
<br>https://xs.axznbh.cn/
<br>https://xs.xzruck.cn/
<br>https://xs.oxzdpn.cn/
<br>https://xs.iisxzf.cn/
<br>https://bi.ijxzvm.cn/
<br>https://bi.axznbh.cn/
<br>https://bi.xzruck.cn/
<br>https://bi.oxzdpn.cn/
<br>https://bi.iisxzf.cn/
<br>https://xy.ijxzvm.cn/
<br>https://xy.axznbh.cn/
<br>https://xy.xzruck.cn/
<br>https://xy.oxzdpn.cn/
<br>https://xy.iisxzf.cn/
<br>https://bo.ijxzvm.cn/
<br>https://bo.axznbh.cn/
<br>https://bo.xzruck.cn/
<br>https://bo.oxzdpn.cn/
<br>https://bo.iisxzf.cn/
<br>https://fe.ijxzvm.cn/
<br>https://fe.axznbh.cn/
<br>https://fe.xzruck.cn/
<br>https://fe.oxzdpn.cn/
<br>https://fe.iisxzf.cn/
<br>https://ju.ijxzvm.cn/
<br>https://ju.axznbh.cn/
<br>https://ju.xzruck.cn/
<br>https://ju.oxzdpn.cn/
<br>https://ju.iisxzf.cn/
<br>https://nk.ijxzvm.cn/
<br>https://nk.axznbh.cn/
<br>https://nk.xzruck.cn/
<br>https://nk.oxzdpn.cn/
<br>https://nk.iisxzf.cn/
<br>https://rb.ijxzvm.cn/
<br>https://rb.axznbh.cn/
<br>https://rb.xzruck.cn/
<br>https://rb.oxzdpn.cn/
<br>https://rb.iisxzf.cn/
<br>https://vr.ijxzvm.cn/
<br>https://vr.axznbh.cn/
<br>https://vr.xzruck.cn/
<br>https://vr.oxzdpn.cn/
<br>https://vr.iisxzf.cn/
<br>https://zh.ijxzvm.cn/
<br>https://zh.axznbh.cn/
<br>https://zh.xzruck.cn/
<br>https://zh.oxzdpn.cn/
<br>https://zh.iisxzf.cn/
<br>https://dx.ijxzvm.cn/
<br>https://dx.axznbh.cn/
<br>https://dx.xzruck.cn/
<br>https://dx.oxzdpn.cn/
<br>https://dx.iisxzf.cn/
<br>https://hn.ijxzvm.cn/
<br>https://hn.axznbh.cn/
<br>https://hn.xzruck.cn/
<br>https://hn.oxzdpn.cn/
<br>https://hn.iisxzf.cn/
<br>https://ld.ijxzvm.cn/
<br>https://ld.axznbh.cn/
<br>https://ld.xzruck.cn/
<br>https://ld.oxzdpn.cn/
<br>https://ld.iisxzf.cn/
<br>https://pt.ijxzvm.cn/
<br>https://pt.axznbh.cn/
<br>https://pt.xzruck.cn/
<br>https://pt.oxzdpn.cn/
<br>https://pt.iisxzf.cn/
<br>https://tj.ijxzvm.cn/
<br>https://tj.axznbh.cn/
<br>https://tj.xzruck.cn/
<br>https://tj.oxzdpn.cn/
<br>https://tj.iisxzf.cn/
<br>https://xz.ijxzvm.cn/
<br>https://xz.axznbh.cn/
<br>https://xz.xzruck.cn/
<br>https://xz.oxzdpn.cn/
<br>https://xz.iisxzf.cn/
<br>https://bp.ijxzvm.cn/
<br>https://bp.axznbh.cn/
<br>https://bp.xzruck.cn/
<br>https://bp.oxzdpn.cn/
<br>https://bp.iisxzf.cn/
<br>https://ff.ijxzvm.cn/
<br>https://ff.axznbh.cn/
<br>https://ff.xzruck.cn/
<br>https://ff.oxzdpn.cn/
<br>https://ff.iisxzf.cn/
<br>https://jv.ijxzvm.cn/
<br>https://jv.axznbh.cn/
<br>https://jv.xzruck.cn/
<br>https://jv.oxzdpn.cn/
<br>https://jv.iisxzf.cn/
<br>https://nl.ijxzvm.cn/
<br>https://nl.axznbh.cn/
<br>https://nl.xzruck.cn/
<br>https://nl.oxzdpn.cn/
<br>https://nl.iisxzf.cn/
<br>https://rj.ijxzvm.cn/
<br>https://rj.axznbh.cn/
<br>https://rj.xzruck.cn/
<br>https://rj.oxzdpn.cn/
<br>https://rj.iisxzf.cn/
<br>https://vz.ijxzvm.cn/
<br>https://vz.axznbh.cn/
<br>https://vz.xzruck.cn/
<br>https://vz.oxzdpn.cn/
<br>https://vz.iisxzf.cn/
<br>https://zp.ijxzvm.cn/
<br>https://zp.axznbh.cn/
<br>https://zp.xzruck.cn/
<br>https://zp.oxzdpn.cn/
<br>https://zp.iisxzf.cn/
<br>https://dg.ijxzvm.cn/
<br>https://dg.axznbh.cn/
<br>https://dg.xzruck.cn/
<br>https://dg.oxzdpn.cn/
<br>https://dg.iisxzf.cn/还有一种更隐蔽的破坏：字段还在，语义变了。<code>status</code> 原来只有 <code>CREATED</code>、<code>PAID</code>、<code>SHIPPED</code>，某天新增了 <code>CANCELLED</code>，消费者代码没有默认分支，直接抛异常。契约测试不一定能发现所有语义问题，但它至少能把消费者显式依赖的枚举范围、字段存在性、响应结构固定下来。</p>
<p>微服务测试需要分层。单元测试验证内部逻辑，集成测试验证模块和外部依赖，契约测试验证服务之间的接口约定，端到端测试验证关键业务链路。把这些手段混在一起，最后往往得到一堆慢、脆、没人愿意维护的测试。<a href="https://martinfowler.com/articles/microservice-testing/">Martin Fowler：Microservice Testing</a></p>
<h2>契约测试到底测什么</h2>
<p>契约测试测的是“请求和响应之间的约定”。消费者发出什么样的请求，期望收到什么样的状态码、响应头、响应体；提供者在给定状态下收到这个请求，是否返回符合契约的响应。它不验证提供者的业务规则是否完整，也不验证数据库事务是否正确。那些属于提供者自己的测试。</p>
<p>契约测试也不等于 API 文档测试。OpenAPI 可以描述接口形状，但它描述的是提供者公开的接口表面，不记录每个消费者实际依赖了哪些字段。消费者驱动契约更窄、更具体，也更接近真实调用。<a href="https://spec.openapis.org/oas/latest.html">OpenAPI Specification</a></p>
<p>一个常见误解是“有了 OpenAPI 就不需要契约测试”。两者可以配合：OpenAPI 做接口说明和代码生成，契约测试保障消费者依赖的兼容性。OpenAPI 是地图，契约是地图上被某个消费者实际走过的那条路。</p>
<h2>消费者驱动契约的工作方式</h2>
<p>消费者端测试运行在消费者代码里。测试启动一个 Pact mock server，消费者客户端向 mock server 发请求。测试把期望响应写在 mock server 上，客户端拿到响应后继续做自己的断言。测试结束时，Pact 生成一份 JSON 契约文件。</p>
<p>契约文件里包含消费者名、提供者名、交互描述、请求、期望响应、匹配规则，以及提供者状态。提供者端验证时，读取契约文件，启动真实提供者，按契约里的请求调用提供者，再用匹配规则比对响应。匹配通过，说明提供者仍然满足该消费者的期望。</p>
<p>Pact 把契约测试拆成消费者测试和提供者验证两段，中间用 pact 文件传递约定。它的文档把这种模式叫消费者驱动契约。<a href="https://docs.pact.io/">Pact：消费者驱动契约</a></p>
<p>Martin Fowler 也专门写过消费者驱动契约：服务提供者不应该单方面决定契约，消费者对接口的实际使用才是契约的来源。<a href="https://martinfowler.com/articles/consumerDrivenContracts.html">Martin Fowler：Consumer-Driven Contracts</a></p>
<h2>契约测试和集成测试的边界</h2>
<p>集成测试通常需要真实数据库、消息队列、第三方服务，启动成本高，失败原因多。契约测试不需要完整环境。消费者端用 mock server，提供者端用自己的测试环境，验证的是接口约定，不是整个系统拓扑。</p>
<p>端到端测试覆盖关键用户路径，价值很高，但数量不能多。它适合验证“下单后库存扣减、支付回调、订单状态流转”这类跨服务业务链路。契约测试适合验证“订单服务返回的 JSON 结构没有破坏前端订单详情页”。两者解决不同层次的问题。</p>
<p>一个健康的测试组合是：大量单元测试，适量契约测试，少量关键端到端测试，再加生产环境监控。契约测试的位置在中间，它比单元测试更贴近服务边界，比端到端测试更快、更稳定。<a href="https://martinfowler.com/articles/practical-test-pyramid.html">Martin Fowler：测试金字塔</a></p>
<h2>契约文件里有什么</h2>
<p>Pact 契约文件不是普通的接口快照。它包含匹配器。消费者可以写“<code>id</code> 是数字”“<code>status</code> 匹配 <code>CREATED|PAID|SHIPPED</code>”“<code>currency</code> 是三个大写字母”，而不是把某个固定值写死。匹配器让契约更稳定，也更能表达消费者真正关心的约束。</p>
<p>Pact 的匹配规则支持类型匹配、正则匹配、数组最小长度、对象包含关系等。用得太松，契约失去保障；用得太紧，提供者正常改动也会失败。边界在于：消费者真正依赖的字段和取值范围要写清楚，不依赖的字段不要过度约束。<a href="https://docs.pact.io/getting_started/matching">Pact：Matching</a></p>
<p>契约文件应该进版本控制，也应该发布到 Pact Broker。只把 pact 文件放在消费者仓库里，提供者很难知道有哪些消费者、哪些版本、哪些环境已经部署。Broker 解决的是契约的分发、版本关联和部署判断。</p>
<h2>Provider States 不是装饰</h2>
<p>提供者验证时，契约里的请求需要一个前置状态。比如“订单 42 存在”“用户没有权限”“库存不足”。Pact 用 provider states 表达这个前置条件。提供者端为每个 state 注册一个处理函数，准备测试数据或清理环境。</p>
<p>Provider states 让契约测试不依赖固定数据库快照。它把“在什么前提下调用接口”显式写出来。没有 states，提供者验证很容易变成一堆硬编码数据，最后谁也不敢改。<a href="https://docs.pact.io/getting_started/provider_states">Pact：Provider States</a></p>
<p>state 的命名要贴近业务，不要写成“准备数据 1”。好的 state 是“订单已支付”“订单已取消”“用户是黑名单用户”。提供者实现 state 时，只准备契约需要的最小数据，不要复制一整条生产链路。</p>
<h2>Pact Broker 与 can-i-deploy</h2>
<p>Pact Broker 是契约和验证结果的仓库。它记录哪个消费者版本发布了哪份契约，哪个提供者版本验证通过，哪个版本部署到了哪个环境。没有 Broker，契约测试仍然能跑，但协作会退化成邮件和聊天记录。</p>
<p><code>can-i-deploy</code> 是 Pact Broker 提供的一个判断工具：在部署某个版本之前，检查它依赖的契约是否都被满足，或者它提供的契约是否被当前环境中的消费者接受。它把“能不能上线”从人工确认变成流水线里的一个检查点。<a href="https://docs.pact.io/pact_broker/can_i_deploy">Pact Broker：can-i-deploy</a></p>
<p>这个检查点很有价值。提供者准备发布新版本，流水线问 Broker：当前生产环境里的消费者版本，是否都验证过这个提供者版本？如果没有，部署就应该停下来。消费者准备发布，也可以问：我依赖的提供者版本，是否满足我的契约？</p>
<h2>代码示例：消费者端 Pact 测试</h2>
<p>下面是一个 Node.js/TypeScript 消费者测试。消费者是 <code>OrderWeb</code>，提供者是 <code>OrderService</code>。测试声明：给定订单 42 存在，请求 <code>GET /orders/42</code>，期望返回订单结构。匹配器只约束消费者真正依赖的内容。</p>
<pre><code class="language-ts">import path from 'node:path';
import { PactV3, MatchersV3 } from '@pact-foundation/pact';

const { like, regex, integer } = MatchersV3;

const provider = new PactV3({
  consumer: 'OrderWeb',
  provider: 'OrderService',
  dir: path.resolve(__dirname, '../pacts'),
});

describe('OrderService contract', () =&gt; {
  it('returns an order for the order detail page', async () =&gt; {
    provider
      .given('order 42 exists')
      .uponReceiving('a request for order 42')
      .withRequest({
        method: 'GET',
        path: '/orders/42',
      })
      .willRespondWith({
        status: 200,
        headers: {
          'Content-Type': 'application/json',
        },
        body: {
          id: integer(42),
          status: regex('CREATED|PAID|SHIPPED', 'PAID'),
          total: like(1999),
          currency: regex('^[A-Z]{3}$', 'CNY'),
        },
      });

    await provider.executeTest(async (mockServer) =&gt; {
      const client = new OrderClient(mockServer.url);
      const order = await client.getOrder(42);

      expect(order.id).toBe(42);
      expect(order.status).toBe('PAID');
      expect(order.currency).toBe('CNY');
    });
  });
});
</code></pre>
<p>这段测试的重点不是断言 <code>total</code> 等于 <code>1999</code>，而是断言它是一个数字。提供者把 <code>1999</code> 改成 <code>2099</code>，契约不应该失败；提供者把 <code>total</code> 改成字符串，契约应该失败。匹配器表达的是消费者依赖的“形状”和“约束”。</p>
<h2>代码示例：提供者端验证</h2>
<p>提供者端读取 Pact Broker 里的契约，启动真实服务，按 provider states 准备数据，然后回放请求、比对响应。下面的例子使用 Pact JS 的 Verifier。<code>stateHandlers</code> 负责准备和清理数据。</p>
<pre><code class="language-ts">import { Verifier } from '@pact-foundation/pact';
import { seedOrder, deleteOrder } from './test-data';

const opts = {
  provider: 'OrderService',
  providerBaseUrl: 'http://localhost:3000',
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL!,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  publishVerificationResult: true,
  providerVersion: process.env.GIT_COMMIT!,
  consumerVersionSelectors: [
    { mainBranch: true },
    { deployedOrReleased: true },
  ],
  stateHandlers: {
    'order 42 exists': async () =&gt; {
      await seedOrder({
        id: 42,
        status: 'PAID',
        total: 1999,
        currency: 'CNY',
      });
    },
    'order 42 does not exist': async () =&gt; {
      await deleteOrder(42);
    },
  },
};

new Verifier(opts)
  .verifyProvider()
  .then(() =&gt; {
    console.log('Pact verification completed');
  })
  .catch((error) =&gt; {
    console.error('Pact verification failed', error);
    process.exit(1);
  });
</code></pre>
<p><code>publishVerificationResult</code> 把验证结果写回 Broker。<code>consumerVersionSelectors</code> 决定验证哪些消费者版本。常见策略是验证主分支上的消费者，以及已经部署到生产环境的消费者。不要把所有历史版本都拉进来验证，那会让流水线越来越慢。</p>
<h2>代码示例：Spring Cloud Contract</h2>
<p>JVM 生态里，Spring Cloud Contract 也提供契约测试能力。它可以从契约 DSL 生成提供者测试，也可以生成消费者端 stub。下面是一个 Groovy DSL 契约，描述 <code>GET /orders/42</code> 的响应。</p>
<pre><code class="language-groovy">Contract.make {
    description &quot;get order by id&quot;

    request {
        method GET()
        url &quot;/orders/42&quot;
    }

    response {
        status OK()
        headers {
            contentType(applicationJson())
        }
        body([
            id      : 42,
            status  : &quot;PAID&quot;,
            total   : 1999,
            currency: &quot;CNY&quot;
        ])
    }
}
</code></pre>
<p>Spring Cloud Contract 的定位和 Pact 不完全一样。它更贴近 Spring 生态，擅长在 JVM 服务之间生成 stub 和测试。Pact 更强调消费者驱动、Broker 协作和跨语言。选哪个取决于团队技术栈和协作方式，不是哪个“更高级”。<a href="https://spring.io/projects/spring-cloud-contract">Spring Cloud Contract</a></p>
<h2>代码示例：流水线里的契约发布与部署判断</h2>
<p>消费者测试生成 pact 文件后，流水线把契约发布到 Broker。提供者验证通过后，流水线再判断能否部署。下面的命令使用 <code>pact-broker</code> CLI。</p>
<pre><code class="language-bash">npx pact-broker publish ./pacts \
  --consumer-app-version &quot;$GIT_COMMIT&quot; \
  --branch &quot;$GIT_BRANCH&quot; \
  --broker-base-url &quot;$PACT_BROKER_BASE_URL&quot; \
  --broker-token &quot;$PACT_BROKER_TOKEN&quot;
</code></pre>
<pre><code class="language-bash">npx pact-broker can-i-deploy \
  --pacticipant OrderService \
  --version &quot;$GIT_COMMIT&quot; \
  --to-environment production \
  --broker-base-url &quot;$PACT_BROKER_BASE_URL&quot; \
  --broker-token &quot;$PACT_BROKER_TOKEN&quot;
</code></pre>
<p>这两步应该放在部署之前。发布契约让提供者知道有新消费者；<code>can-i-deploy</code> 让部署系统知道当前版本是否满足环境里的契约关系。流水线失败时，不要让人工点“继续”，那会把契约测试变成摆设。</p>
<h2>常见坑：契约写得太像快照</h2>
<p>最常见的坑是把契约写成完整响应快照。消费者只用了 <code>id</code>、<code>status</code>、<code>total</code>，契约里却把整个响应对象所有字段、所有嵌套结构、所有固定值都写进去。提供者新增一个字段，契约失败；提供者改一个无关字段，契约失败。最后团队开始讨厌契约测试。</p>
<p>契约应该围绕消费者依赖写。消费者没用的字段，不要写进契约。必须用的字段，用匹配器表达约束。枚举值要写清楚消费者能处理的范围。数组要写最小长度。错误响应也要覆盖，尤其是消费者会解析的错误结构。</p>
<h2>常见坑：Provider States 泄漏业务细节</h2>
<p>Provider states 是提供者和消费者之间的测试协作点。它不应该泄漏提供者内部数据库结构。消费者写“订单 42 存在”，提供者准备数据；消费者不应该写“<code>order_table</code> 里 <code>status=PAID</code>”。前者是业务状态，后者是实现细节。</p>
<p>state 处理函数也要保持幂等。同一个 state 可能被多个契约使用，也可能在本地和 CI 重复执行。准备数据前先清理，或者使用唯一 ID，避免测试之间互相污染。数据库事务回滚不一定适用于所有场景，尤其是提供者通过 HTTP 调用真实服务时。</p>
<h2>常见坑：只做消费者测试，不做提供者验证</h2>
<p>只生成 pact 文件，不跑提供者验证，等于写了一份没人执行的期望。消费者测试能证明消费者代码在 mock 下工作，但不能证明真实提供者满足契约。提供者验证才是闭环。</p>
<p>提供者验证要跑在真实提供者上。可以用 Testcontainers 启动数据库，也可以用内存数据库或测试替身，但接口层必须是真实代码。不要用另一个 mock 去验证契约，那样只是把 mock 对 mock 的谎言又演了一遍。<a href="https://testcontainers.com/">Testcontainers</a></p>
<h2>常见坑：没有版本和环境信息</h2>
<p>契约测试的价值很大一部分来自版本关联。消费者版本、提供者版本、契约版本、验证结果、部署环境，这些信息缺一不可。只存一个 <code>pact.json</code> 文件，无法回答“生产环境里的消费者是否兼容这个提供者版本”。</p>
<p>Pact Broker 用 pacticipant、version、branch、environment、deployment 这些概念建立关系。流水线要把 Git commit、分支、环境写进去。没有这些信息，<code>can-i-deploy</code> 就没有判断依据。<a href="https://docs.pact.io/pact_broker">Pact Broker</a></p>
<h2>契约测试和兼容性策略</h2>
<p>契约测试能发现破坏性变更，但不能自动决定所有兼容性策略。新增可选字段通常兼容；删除消费者依赖的字段不兼容；把字段类型从数字改成字符串不兼容；新增枚举值对没有默认分支的消费者不兼容。团队需要把这些规则写进评审清单。</p>
<p>版本管理也要配合。消费者发布新契约时，提供者不一定立刻验证。Broker 的 <code>can-i-deploy</code> 可以阻止不兼容的部署，但不能替代沟通。重大变更仍然需要提前通知消费者，必要时做双版本过渡。契约测试是安全网，不是取消沟通的理由。</p>
<h2>契约测试和 OpenAPI、生产监控怎么配合</h2>
<p>OpenAPI 适合描述公开 API，生成 SDK，做文档门户。契约测试适合记录消费者实际依赖。两者可以同时存在：OpenAPI 定义接口表面，契约测试验证关键消费者。不要试图让一个工具解决所有问题。</p>
<p>生产监控也不能省。契约测试验证的是测试环境里的接口约定，生产环境还有网络、认证、限流、数据分布、第三方服务。关键接口要有错误率、延迟、响应结构异常监控。契约测试把问题左移，生产监控兜住剩余风险。</p>
<h2>团队落地路线</h2>
<p>第一步，选一个消费者和提供者都相对稳定的接口。不要一上来就全公司推广。选订单详情、用户资料、商品价格这类调用频繁、字段明确的接口。消费者端写 Pact 测试，提供者端接验证，跑通一条完整链路。</p>
<p>第二步，把 pact 文件发布到 Broker，流水线加 <code>can-i-deploy</code>。先观察，不阻塞发布。等团队熟悉流程，再逐步把关键服务设为必须通过。第三步，整理 provider states 规范、匹配器规范、契约评审清单。最后才扩大范围。</p>
<p>落地过程中，最容易失败的不是技术，而是责任边界。消费者要负责写清楚自己依赖什么，提供者要负责验证并发布验证结果。平台团队负责 Broker、流水线和规范。没人负责的契约测试，最后一定烂掉。</p>
<h2>结语</h2>
<p>契约测试不是银弹。它不能替代业务测试，不能保证性能，不能发现所有安全问题。它解决的是一个很具体、很常见的问题：微服务接口在频繁变更中，消费者依赖的约定有没有被破坏。</p>
<p>把消费者期望写成契约，把契约放进流水线，把验证结果和部署判断连起来。接口保障就从“联调时再说”变成了“上线前已经知道”。这件事不花哨，但很值。</p>