<h1>单元测试怎么写：FIRST原则与测试金字塔</h1>
<p>不少团队把单元测试写成覆盖率报表。测试跑得慢，互相影响，失败后靠猜。问题不在 JUnit、pytest、Jest 这些工具，在写法。FIRST 是底线，测试金字塔是预算。下面按真实项目的写法拆开，给代码，也给踩坑经验。</p>
<h2>先把“单元”说清楚</h2>
<p>单元测试测什么？一个函数、一个类、一个模块的核心行为。它不启动浏览器，不连真实数据库，不发 HTTP 请求，不读真实文件系统。外部依赖用测试替身隔开。很多争论来自边界不清：有人把带数据库的测试叫单元测试，有人把 Mock 满天飞的测试也叫单元测试。名字不重要，隔离级别要清楚。</p>
<p>测试替身常见三类。Stub 给固定返回值。Mock 验证交互。Fake 用轻量实现替代真实依赖，比如内存仓库。三者不是同义词。写测试前先问：我要验证状态，还是验证协作？状态断言通常更稳。交互断言更贴近实现细节，容易把测试写脆。Martin Fowler 在《Mocks Aren't Stubs》里把差别讲得很透，值得每年重读一次：<a href="https://martinfowler.com/articles/mocksArentStubs.html">Mocks Aren’t Stubs</a>。</p>
<p>一个纯计算函数最好测。没有依赖，输入输出明确。看下面这个折扣计算：</p>
<pre><code class="language-java">public final class DiscountCalculator {
    public int discountFor(int totalCents, boolean member) {
        if (totalCents &lt; 0) {
            throw new IllegalArgumentException(&quot;totalCents must be &gt;= 0&quot;);
        }
        if (!member) {
            return 0;
        }
        if (totalCents &gt;= 10_000) {
            return totalCents / 10;
        }
        return totalCents / 20;
    }
}
</code></pre>
<p>测试直接给输入，断言输出。不需要 Mock。不需要 Spring 容器。失败信息一眼能懂。</p>
<pre><code class="language-java">import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import static org.assertj.core.api.Assertions.assertThat;

class DiscountCalculatorTest {
    private final DiscountCalculator calculator = new DiscountCalculator();

    @ParameterizedTest(name = &quot;总价 {0} 分，会员={1}，折扣 {2} 分&quot;)
    @CsvSource({
        &quot;0, true, 0&quot;,
        &quot;999, true, 49&quot;,
        &quot;1000, true, 50&quot;,
        &quot;9999, true, 499&quot;,
        &quot;10000, true, 1000&quot;,
        &quot;10000, false, 0&quot;
    })
    void calculatesMemberDiscount(int totalCents, boolean member, int expected) {
        assertThat(calculator.discountFor(totalCents, member)).isEqualTo(expected);
    }

    @ParameterizedTest
    @CsvSource({&quot;-1, true&quot;, &quot;-100, false&quot;})
    void rejectsNegativeTotal(int totalCents, boolean member) {
        org.junit.jupiter.api.Assertions.assertThrows(
            IllegalArgumentException.class,
            () -&gt; calculator.discountFor(totalCents, member)
        );
    }
}
</code></pre>
<p>这段测试有一个细节：参数化测试名带业务值。失败时不用翻代码找第几行。测试代码也是生产代码，可读性不是装饰。</p>
<h2>FIRST：五个词，五条工程约束</h2>
<p><br>https://hw.ijxzvm.cn/
<br>https://hw.axznbh.cn/
<br>https://hw.xzruck.cn/
<br>https://hw.oxzdpn.cn/
<br>https://hw.iisxzf.cn/
<br>https://lm.ijxzvm.cn/
<br>https://lm.axznbh.cn/
<br>https://lm.xzruck.cn/
<br>https://lm.oxzdpn.cn/
<br>https://lm.iisxzf.cn/
<br>https://oc.ijxzvm.cn/
<br>https://oc.axznbh.cn/
<br>https://oc.xzruck.cn/
<br>https://oc.oxzdpn.cn/
<br>https://oc.iisxzf.cn/
<br>https://ss.ijxzvm.cn/
<br>https://ss.axznbh.cn/
<br>https://ss.xzruck.cn/
<br>https://ss.oxzdpn.cn/
<br>https://ss.iisxzf.cn/
<br>https://oi.ijxzvm.cn/
<br>https://oi.axznbh.cn/
<br>https://oi.xzruck.cn/
<br>https://oi.oxzdpn.cn/
<br>https://oi.iisxzf.cn/
<br>https://sy.ijxzvm.cn/
<br>https://sy.axznbh.cn/
<br>https://sy.xzruck.cn/
<br>https://sy.oxzdpn.cn/
<br>https://sy.iisxzf.cn/
<br>https://wo.ijxzvm.cn/
<br>https://wo.axznbh.cn/
<br>https://wo.xzruck.cn/
<br>https://wo.oxzdpn.cn/
<br>https://wo.iisxzf.cn/
<br>https://ae.ijxzvm.cn/
<br>https://ae.axznbh.cn/
<br>https://ae.xzruck.cn/
<br>https://ae.oxzdpn.cn/
<br>https://ae.iisxzf.cn/
<br>https://eu.ijxzvm.cn/
<br>https://eu.axznbh.cn/
<br>https://eu.xzruck.cn/
<br>https://eu.oxzdpn.cn/
<br>https://eu.iisxzf.cn/
<br>https://ik.ijxzvm.cn/
<br>https://ik.axznbh.cn/
<br>https://ik.xzruck.cn/
<br>https://ik.oxzdpn.cn/
<br>https://ik.iisxzf.cn/
<br>https://ma.ijxzvm.cn/
<br>https://ma.axznbh.cn/
<br>https://ma.xzruck.cn/
<br>https://ma.oxzdpn.cn/
<br>https://ma.iisxzf.cn/
<br>https://qq.ijxzvm.cn/
<br>https://qq.axznbh.cn/
<br>https://qq.xzruck.cn/
<br>https://qq.oxzdpn.cn/
<br>https://qq.iisxzf.cn/
<br>https://ug.ijxzvm.cn/
<br>https://ug.axznbh.cn/
<br>https://ug.xzruck.cn/
<br>https://ug.oxzdpn.cn/
<br>https://ug.iisxzf.cn/
<br>https://yw.ijxzvm.cn/
<br>https://yw.axznbh.cn/
<br>https://yw.xzruck.cn/
<br>https://yw.oxzdpn.cn/
<br>https://yw.iisxzf.cn/
<br>https://cm.ijxzvm.cn/
<br>https://cm.axznbh.cn/
<br>https://cm.xzruck.cn/
<br>https://cm.oxzdpn.cn/
<br>https://cm.iisxzf.cn/
<br>https://gc.ijxzvm.cn/
<br>https://gc.axznbh.cn/
<br>https://gc.xzruck.cn/
<br>https://gc.oxzdpn.cn/
<br>https://gc.iisxzf.cn/
<br>https://ks.ijxzvm.cn/
<br>https://ks.axznbh.cn/
<br>https://ks.xzruck.cn/
<br>https://ks.oxzdpn.cn/
<br>https://ks.iisxzf.cn/
<br>https://cn.ijxzvm.cn/
<br>https://cn.axznbh.cn/
<br>https://cn.xzruck.cn/
<br>https://cn.oxzdpn.cn/
<br>https://cn.iisxzf.cn/
<br>https://gd.ijxzvm.cn/
<br>https://gd.axznbh.cn/
<br>https://gd.xzruck.cn/
<br>https://gd.oxzdpn.cn/
<br>https://gd.iisxzf.cn/
<br>https://kt.ijxzvm.cn/
<br>https://kt.axznbh.cn/
<br>https://kt.xzruck.cn/
<br>https://kt.oxzdpn.cn/
<br>https://kt.iisxzf.cn/
<br>https://oj.ijxzvm.cn/
<br>https://oj.axznbh.cn/
<br>https://oj.xzruck.cn/
<br>https://oj.oxzdpn.cn/
<br>https://oj.iisxzf.cn/
<br>https://sz.ijxzvm.cn/
<br>https://sz.axznbh.cn/
<br>https://sz.xzruck.cn/
<br>https://sz.oxzdpn.cn/
<br>https://sz.iisxzf.cn/
<br>https://wx.ijxzvm.cn/
<br>https://wx.axznbh.cn/
<br>https://wx.xzruck.cn/
<br>https://wx.oxzdpn.cn/
<br>https://wx.iisxzf.cn/
<br>https://an.ijxzvm.cn/
<br>https://an.axznbh.cn/
<br>https://an.xzruck.cn/
<br>https://an.oxzdpn.cn/
<br>https://an.iisxzf.cn/
<br>https://ed.ijxzvm.cn/
<br>https://ed.axznbh.cn/
<br>https://ed.xzruck.cn/
<br>https://ed.oxzdpn.cn/
<br>https://ed.iisxzf.cn/
<br>https://it.ijxzvm.cn/
<br>https://it.axznbh.cn/
<br>https://it.xzruck.cn/
<br>https://it.oxzdpn.cn/
<br>https://it.iisxzf.cn/
<br>https://mj.ijxzvm.cn/
<br>https://mj.axznbh.cn/
<br>https://mj.xzruck.cn/
<br>https://mj.oxzdpn.cn/
<br>https://mj.iisxzf.cn/
<br>https://qz.ijxzvm.cn/
<br>https://qz.axznbh.cn/
<br>https://qz.xzruck.cn/
<br>https://qz.oxzdpn.cn/
<br>https://qz.iisxzf.cn/
<br>https://up.ijxzvm.cn/
<br>https://up.axznbh.cn/
<br>https://up.xzruck.cn/
<br>https://up.oxzdpn.cn/
<br>https://up.iisxzf.cn/
<br>https://yf.ijxzvm.cn/
<br>https://yf.axznbh.cn/
<br>https://yf.xzruck.cn/
<br>https://yf.oxzdpn.cn/
<br>https://yf.iisxzf.cn/
<br>https://cv.ijxzvm.cn/
<br>https://cv.axznbh.cn/
<br>https://cv.xzruck.cn/
<br>https://cv.oxzdpn.cn/
<br>https://cv.iisxzf.cn/
<br>https://gl.ijxzvm.cn/
<br>https://gl.axznbh.cn/
<br>https://gl.xzruck.cn/
<br>https://gl.oxzdpn.cn/
<br>https://gl.iisxzf.cn/
<br>https://kb.ijxzvm.cn/
<br>https://kb.axznbh.cn/
<br>https://kb.xzruck.cn/
<br>https://kb.oxzdpn.cn/
<br>https://kb.iisxzf.cn/
<br>https://or.ijxzvm.cn/
<br>https://or.axznbh.cn/
<br>https://or.xzruck.cn/
<br>https://or.oxzdpn.cn/
<br>https://or.iisxzf.cn/
<br>https://kh.ijxzvm.cn/
<br>https://kh.axznbh.cn/
<br>https://kh.xzruck.cn/
<br>https://kh.oxzdpn.cn/
<br>https://kh.iisxzf.cn/
<br>https://ox.ijxzvm.cn/
<br>https://ox.axznbh.cn/
<br>https://ox.xzruck.cn/
<br>https://ox.oxzdpn.cn/
<br>https://ox.iisxzf.cn/
<br>https://sn.ijxzvm.cn/
<br>https://sn.axznbh.cn/
<br>https://sn.xzruck.cn/
<br>https://sn.oxzdpn.cn/
<br>https://sn.iisxzf.cn/
<br>https://wd.ijxzvm.cn/
<br>https://wd.axznbh.cn/
<br>https://wd.xzruck.cn/
<br>https://wd.oxzdpn.cn/
<br>https://wd.iisxzf.cn/
<br>https://at.ijxzvm.cn/
<br>https://at.axznbh.cn/
<br>https://at.xzruck.cn/
<br>https://at.oxzdpn.cn/
<br>https://at.iisxzf.cn/
<br>https://ej.ijxzvm.cn/
<br>https://ej.axznbh.cn/
<br>https://ej.xzruck.cn/
<br>https://ej.oxzdpn.cn/
<br>https://ej.iisxzf.cn/FIRST 指 Fast、Independent、Repeatable、Self-validating、Timely。微软的单元测试最佳实践也强调快速、隔离、可重复、自检查、及时这些属性：<a href="https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices">Microsoft 单元测试最佳实践</a>。这五个词不是口号，每一项都对应具体写法。</p>
<h3>Fast：慢测试会毁掉反馈循环</h3>
<p>单元测试要快。单测套件在本地跑几十秒，开发者愿意跑。跑十分钟，大家就会跳过。快不是追求数字好看，是保护反馈频率。一个测试里出现 <code>Thread.sleep(2000)</code>，套件就开始腐烂。出现真实网络请求，CI 会教你做人。</p>
<p>快的做法很具体。别在单元测试里连数据库。别启动完整应用上下文。别等异步队列。时间、随机数、网络、文件系统都从边界注入。测试里用固定值替代。并行执行可以开，但前提是测试独立。并行不能修复共享状态。</p>
<p>JUnit 参数化测试适合覆盖边界。边界值别只写一个。零、负数、临界点、临界点加一，这些值最能抓 bug。JUnit 用户指南里对参数化和生命周期有完整说明：<a href="https://junit.org/junit5/docs/current/user-guide/">JUnit 5 用户指南</a>。</p>
<h3>Independent：测试之间不能有顺序依赖</h3>
<p>独立是很多团队最容易破的底线。测试 A 往数据库插一条数据，测试 B 读这条数据。测试 J 依赖测试 C 先跑。单跑通过，全量失败。更糟的是偶发通过。排查成本极高。</p>
<p>每个测试自己准备数据。每个测试自己清理。用 <code>@BeforeEach</code> 建新对象，别用共享可变静态字段。测试类里少用 <code>@BeforeAll</code> 改全局状态。随机端口、临时目录、唯一 ID 都用隔离手段。测试顺序随机化能暴露问题，但不要靠随机化当解药。发现依赖就修。</p>
<p>pytest 的 fixture 可以控制作用域。默认函数级隔离更安全。需要模块级资源时再显式声明。看一个隔离写法：</p>
<pre><code class="language-python">import pytest

class InMemoryUserRepository:
    def __init__(self):
        self._users = {}

    def save(self, user):
        self._users[user[&quot;id&quot;]] = user

    def find_by_id(self, user_id):
        return self._users.get(user_id)


@pytest.fixture
def repo():
    return InMemoryUserRepository()


def test_saves_user(repo):
    repo.save({&quot;id&quot;: &quot;u-1&quot;, &quot;name&quot;: &quot;Ada&quot;})
    assert repo.find_by_id(&quot;u-1&quot;)[&quot;name&quot;] == &quot;Ada&quot;


def test_missing_user_returns_none(repo):
    assert repo.find_by_id(&quot;u-404&quot;) is None
</code></pre>
<p>两个测试不共享同一个 <code>repo</code>。fixture 默认函数级，每个测试拿到新实例。pytest 文档对 fixture 作用域和自动清理有详细说明：<a href="https://docs.pytest.org/en/stable/how-to/fixtures.html">pytest fixture 文档</a>。</p>
<h3>Repeatable：今天过，明天也要过</h3>
<p>可重复意味着同一份代码，在本地、CI、同事机器上结果一致。时区、语言环境、当前时间、随机种子、外部服务、网络抖动都会破坏可重复性。单元测试里读到 <code>Instant.now()</code>，跨天可能失败。读到默认时区，海外同事机器可能失败。读到随机 UUID，断言写死就失败。</p>
<p>处理办法不复杂。时间通过 <code>Clock</code> 注入。随机数通过 <code>Random</code> 注入。文件路径用临时目录。网络调用放到集成测试。测试数据固定，但不要过度依赖外部环境。可重复性不是“我这台机器能跑”，是“任何干净环境都能跑”。</p>
<pre><code class="language-java">import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;

public class TrialService {
    private final Clock clock;

    public TrialService(Clock clock) {
        this.clock = clock;
    }

    public boolean isTrialActive(Instant startedAt) {
        Instant now = clock.instant();
        return now.isBefore(startedAt.plusSeconds(14L * 24 * 60 * 60));
    }
}
</code></pre>
<pre><code class="language-java">import org.junit.jupiter.api.Test;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;

import static org.assertj.core.api.Assertions.assertThat;

class TrialServiceTest {
    @Test
    void trialIsActiveBeforeFourteenDays() {
        Clock fixed = Clock.fixed(
            Instant.parse(&quot;2025-01-10T00:00:00Z&quot;),
            ZoneOffset.UTC
        );
        TrialService service = new TrialService(fixed);

        assertThat(service.isTrialActive(Instant.parse(&quot;2025-01-01T00:00:00Z&quot;)))
            .isTrue();
    }

    @Test
    void trialExpiresAtFourteenDays() {
        Clock fixed = Clock.fixed(
            Instant.parse(&quot;2025-01-15T00:00:00Z&quot;),
            ZoneOffset.UTC
        );
        TrialService service = new TrialService(fixed);

        assertThat(service.isTrialActive(Instant.parse(&quot;2025-01-01T00:00:00Z&quot;)))
            .isFalse();
    }
}
</code></pre>
<p>固定时钟把“时间”变成输入。测试不再受运行日期影响。这个设计顺带提升了生产代码可测性。可测性差往往不是测试问题，是设计问题。</p>
<h3>Self-validating：结果必须自动判定</h3>
<p>测试要自己给结论。通过就是通过，失败就是失败。不要靠人看日志。不要 <code>System.out.println</code> 后人工比对。不要只断言“没抛异常”。断言要明确、具体、有业务含义。</p>
<p>自验证测试有几个信号。一个测试只表达一个行为。断言在 Act 之后集中出现。失败信息能指出期望值和实际值。异常测试断言类型和关键消息。集合断言用包含、排序、大小，不依赖字符串拼接。浮点数用误差范围。异步测试用等待条件，不用固定睡眠。</p>
<p>Jest 的 <code>expect</code> 提供很多可读断言。失败输出会展示差异。写测试时别把断言藏进工具函数，除非工具函数名字足够清楚。Jest 文档对匹配器有完整列表：<a href="https://jestjs.io/docs/expect">Jest Expect 文档</a>。</p>
<pre><code class="language-ts">type Price = {
  amount: number;
  currency: &quot;CNY&quot; | &quot;USD&quot;;
};

export function applyCoupon(price: Price, percentOff: number): Price {
  if (percentOff &lt; 0 || percentOff &gt; 100) {
    throw new RangeError(&quot;percentOff must be between 0 and 100&quot;);
  }
  const factor = (100 - percentOff) / 100;
  return {
    ...price,
    amount: Math.round(price.amount * factor)
  };
}
</code></pre>
<pre><code class="language-ts">import { applyCoupon } from &quot;./pricing&quot;;

describe(&quot;applyCoupon&quot;, () =&gt; {
  it(&quot;applies ten percent off and rounds to cents&quot;, () =&gt; {
    expect(applyCoupon({ amount: 1999, currency: &quot;CNY&quot; }, 10)).toEqual({
      amount: 1799,
      currency: &quot;CNY&quot;
    });
  });

  it(&quot;rejects percentOff below zero&quot;, () =&gt; {
    expect(() =&gt; applyCoupon({ amount: 100, currency: &quot;CNY&quot; }, -1))
      .toThrow(RangeError);
  });

  it(&quot;rejects percentOff above one hundred&quot;, () =&gt; {
    expect(() =&gt; applyCoupon({ amount: 100, currency: &quot;CNY&quot; }, 101))
      .toThrow(&quot;percentOff must be between 0 and 100&quot;);
  });
});
</code></pre>
<p>注意这里断言了异常消息。异常消息是 API 的一部分吗？看项目约定。如果是给用户看的错误，断言消息合理。如果消息经常改，断言类型加错误码更稳。别为了覆盖率断言无意义内容。</p>
<h3>Timely：测试和代码一起长出来</h3>
<p>Timely 不是“必须 TDD 才算单元测试”。它强调测试要及时写。等页面做完再补测试，通常补的是快乐路径。等代码长成巨型类再写测试，通常只能测外层。测试先行能逼出可测设计。先写调用方，再写实现，接口自然变小。</p>
<p>TDD 的红绿重构循环大家都知道。真正有用的是“先写失败测试”这个动作。它强迫你明确行为。测试没失败过，可能根本没测到东西。断言写错、路径没走到、Mock 没生效，都会让测试假通过。看一次红灯，再让它变绿，心里踏实。</p>
<p>Martin Fowler 对 TDD 的边界有平实讨论：<a href="https://martinfowler.com/bliki/TestDrivenDevelopment.html">Test-Driven Development</a>。不必把 TDD 当宗教。把“先定义行为”当习惯更有价值。</p>
<h2>测试金字塔：不是画图，是资源分配</h2>
<p>测试金字塔常见三层：单元测试多，集成测试少，端到端测试更少。越往上，真实度越高，速度越慢，维护成本越高，失败定位越难。金字塔不是要求每个项目按固定比例分配。它提醒你：核心逻辑用大量快速测试保护，跨边界行为用少量集成测试验证，关键用户旅程用极少量 E2E 兜底。</p>
<p>Martin Fowler 在 Test Pyramid 里解释了这个结构背后的成本与反馈逻辑：<a href="https://martinfowler.com/bliki/TestPyramid.html">Test Pyramid</a>。很多团队把金字塔倒过来，写了大量 E2E，单元测试很少。结果 CI 跑一小时，失败后不知道是 UI 选择器变了，还是后端接口挂了，还是测试环境数据脏了。</p>
<h3>单元测试层：快，覆盖行为</h3>
<p>单元测试层负责业务规则、边界条件、错误处理、状态转换。它不负责证明数据库能连上，也不负责证明浏览器能打开。它要快，要独立，要能定位。订单折扣、库存扣减规则、权限判断、金额计算、状态机迁移，都适合放这一层。</p>
<p>单元测试不是“每个 getter 都写一个”。没有行为的代码不值得测。测试要盯住会变的决策点。一个 <code>if</code> 分支背后通常有业务规则。规则有名字，测试名就该有名字。别写 <code>testCalculate1</code>。写 <code>rejectsOrderWhenStockIsInsufficient</code>。名字是文档，失败报告第一眼就看它。</p>
<h3>集成测试层：验证边界协作</h3>
<p>集成测试验证模块和真实基础设施的协作。数据库 SQL 对不对，ORM 映射对不对，消息序列化对不对，HTTP 客户端配置对不对，这些单元测试替身证明不了。集成测试可以慢一些，数量要控制。每个集成测试要有明确边界：测仓库就只测仓库，别把整个用户旅程塞进来。</p>
<p>数据库集成测试常用 Testcontainers。它启动真实数据库容器，测试结束清理。比 H2 更接近生产，比共享测试库更隔离。Testcontainers 官方文档给了多语言示例：<a href="https://testcontainers.com/guides/">Testcontainers Guides</a>。</p>
<pre><code class="language-java">import org.junit.jupiter.api.Test;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
class OrderRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer&lt;?&gt; postgres =
        new PostgreSQLContainer&lt;&gt;(&quot;postgres:16-alpine&quot;);

    @Test
    void persistsAndReadsOrderTotal() throws Exception {
        try (Connection connection = DriverManager.getConnection(
                postgres.getJdbcUrl(),
                postgres.getUsername(),
                postgres.getPassword())) {
            connection.createStatement().execute(&quot;&quot;&quot;
                create table orders (
                    id varchar(64) primary key,
                    total_cents int not null
                )
            &quot;&quot;&quot;);
            connection.createStatement().execute(&quot;&quot;&quot;
                insert into orders (id, total_cents) values ('o-1', 2599)
            &quot;&quot;&quot;);

            ResultSet rs = connection.createStatement()
                .executeQuery(&quot;select total_cents from orders where id = 'o-1'&quot;);

            assertThat(rs.next()).isTrue();
            assertThat(rs.getInt(&quot;total_cents&quot;)).isEqualTo(2599);
        }
    }
}
</code></pre>
<p>这段是集成测试，不是单元测试。它启动容器，跑 SQL。放进单元测试套件会拖慢反馈。项目里要分目录、分任务、分 CI 阶段。名字和位置都要诚实。</p>
<h3>端到端层：少而关键</h3>
<p>E2E 测试从用户视角走完整链路。登录、下单、支付、回调、发货，这类关键旅程值得少量 E2E。E2E 不适合覆盖所有分支。它慢，脆弱，调试成本高。选择器一改就红，测试环境一抖就红。</p>
<p>Playwright 这类工具提供自动等待、追踪、多浏览器能力。官方文档对最佳实践有说明：<a href="https://playwright.dev/docs/best-practices">Playwright Best Practices</a>。E2E 要写少，写稳。用角色和标签定位，别依赖脆弱 CSS。测试数据独立生成。失败保留 trace。重试要谨慎，重试掩盖真实问题。</p>
<p>Google Testing Blog 有一篇经典文章谈“别写太多端到端测试”，核心观点今天依然成立：<a href="https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html">Just Say No to More End-to-End Tests</a>。测试组合要算账。E2E 的反馈速度和稳定性成本远高于单元测试。</p>
<h2>一个单元测试怎么写：从命名到断言</h2>
<p>写测试有固定骨架。Arrange、Act、Assert。准备数据，执行行为，断言结果。骨架简单，细节决定可维护性。命名推荐“行为 + 条件 + 结果”。比如 <code>rejectsOrderWhenStockIsInsufficient</code>。读起来像需求。Given-When-Then 也能用，尤其适合业务规则。Martin Fowler 对 Given-When-Then 有简洁说明：<a href="https://martinfowler.com/bliki/GivenWhenThen.html">GivenWhenThen</a>。</p>
<p>一个测试只做一次 Act。多次 Act 往往意味着多个行为。多个行为失败时不好定位。需要测多个输入时用参数化，不要在一个测试里塞十段执行。断言要贴近业务语言。金额断言带单位。时间断言带时区。集合断言说明顺序是否重要。</p>
<p>对象构造复杂时用测试数据构建器。别在每个测试里 <code>new</code> 十个参数。构建器给合理默认值，测试只覆盖关心的字段。默认值要稳定，别用随机。构建器本身也可以有测试，但通常不必。它足够简单。</p>
<h2>Mock 的尺度：只隔边界，不隔逻辑</h2>
<p>Mock 用错是单元测试腐烂的主因。常见错误：把被测类自己的方法 Mock 掉；把值对象 Mock 掉；为了断言调用次数把实现细节写死；一层一层 Mock 到测试只剩框架代码。测试通过只证明 Mock 配置对了，没证明业务对。</p>
<p>原则：Mock 边界。数据库、HTTP、消息队列、时钟、随机源、第三方 SDK，这些是边界。领域对象、值对象、纯计算，不要 Mock。优先 Fake，其次 Stub，最后才 Mock 交互。Fowler 的文章反复提醒，Mock 会把测试耦合到协作方式：<a href="https://martinfowler.com/articles/mocksArentStubs.html">Mocks Aren’t Stubs</a>。</p>
<p>看一个订单服务测试。库存仓库是边界，可以 Mock。订单对象是值对象，不 Mock。被测服务本身不 Mock。</p>
<pre><code class="language-java">public interface InventoryRepository {
    int stockOf(String sku);
}

public class OrderService {
    private final InventoryRepository inventory;

    public OrderService(InventoryRepository inventory) {
        this.inventory = inventory;
    }

    public void placeOrder(String sku, int quantity) {
        if (quantity &lt;= 0) {
            throw new IllegalArgumentException(&quot;quantity must be positive&quot;);
        }
        if (inventory.stockOf(sku) &lt; quantity) {
            throw new IllegalStateException(&quot;insufficient stock&quot;);
        }
    }
}
</code></pre>
<pre><code class="language-java">import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    InventoryRepository inventory;

    @Test
    void rejectsOrderWhenStockIsInsufficient() {
        when(inventory.stockOf(&quot;sku-1&quot;)).thenReturn(2);
        OrderService service = new OrderService(inventory);

        assertThatThrownBy(() -&gt; service.placeOrder(&quot;sku-1&quot;, 3))
            .isInstanceOf(IllegalStateException.class)
            .hasMessage(&quot;insufficient stock&quot;);
    }

    @Test
    void rejectsNonPositiveQuantityBeforeCheckingStock() {
        OrderService service = new OrderService(inventory);

        assertThatThrownBy(() -&gt; service.placeOrder(&quot;sku-1&quot;, 0))
            .isInstanceOf(IllegalArgumentException.class)
            .hasMessage(&quot;quantity must be positive&quot;);
    }
}
</code></pre>
<p>第二个测试没有配置库存返回。它验证参数校验先于库存查询。这算实现细节吗？算行为顺序。如果业务要求非法参数不能触碰库存，这个断言合理。如果顺序不重要，不要断言。测试要保护需求，不是保护当前代码形状。</p>
<p>能用 Fake 时用 Fake。内存仓库通常比 Mock 更好读。Fake 有真实行为，测试可以断言状态。Mock 只验证调用。下面这个 Fake 让测试更像业务：</p>
<pre><code class="language-java">import java.util.HashMap;
import java.util.Map;

public class InMemoryInventoryRepository implements InventoryRepository {
    private final Map&lt;String, Integer&gt; stock = new HashMap&lt;&gt;();

    public void setStock(String sku, int quantity) {
        stock.put(sku, quantity);
    }

    @Override
    public int stockOf(String sku) {
        return stock.getOrDefault(sku, 0);
    }
}
</code></pre>
<pre><code class="language-java">import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThatThrownBy;

class OrderServiceWithFakeTest {
    @Test
    void rejectsOrderWhenFakeInventoryHasTooLittleStock() {
        InMemoryInventoryRepository inventory = new InMemoryInventoryRepository();
        inventory.setStock(&quot;sku-1&quot;, 1);
        OrderService service = new OrderService(inventory);

        assertThatThrownBy(() -&gt; service.placeOrder(&quot;sku-1&quot;, 2))
            .isInstanceOf(IllegalStateException.class)
            .hasMessage(&quot;insufficient stock&quot;);
    }
}
</code></pre>
<p>测试读起来像场景。没有 <code>verify</code>。没有调用次数。换实现时测试不容易碎。</p>
<h2>测试金字塔怎么落到项目结构</h2>
<p>金字塔不是 PPT。它要落到目录、构建任务、CI 阶段。单元测试放 <code>src/test</code> 下的快速任务。集成测试单独标记，比如 JUnit <code>@Tag(&quot;integration&quot;)</code>、pytest marker、Gradle source set。E2E 放独立目录，独立流水线。本地默认跑单元测试。提交 PR 跑单元测试加少量集成测试。合并后跑全量集成。夜间跑 E2E 和更重的兼容性测试。</p>
<p>测试任务要有时长预算。单元测试超过几分钟就要查。慢测试常见原因：启动 Spring 上下文、连数据库、读大文件、网络超时、无意义等待。拆掉这些依赖，或者把测试移到集成层。时长预算是技术债警报。</p>
<p>仓库结构可以这样分。不是唯一答案，重点是边界可见：</p>
<pre><code class="language-text">src/
  main/java/...
  test/java/...                 # 单元测试，默认快速
  integrationTest/java/...      # 集成测试，独立任务
e2e/
  tests/...                     # E2E，独立流水线
</code></pre>
<p>JUnit 标签示例：</p>
<pre><code class="language-java">import org.junit.jupiter.api.Tag;
import org.junit.jupiter.api.Test;

@Tag(&quot;integration&quot;)
class PostgresOrderRepositoryTest {
    @Test
    void readsOrderTotal() {
        // 连接测试数据库或 Testcontainers
    }
}
</code></pre>
<p>Gradle 可以按标签过滤任务。Maven Surefire/Failsafe 也能分。关键不是工具，是默认反馈路径要快。开发者按下测试快捷键，几秒内拿到结果。慢测试不该挡在这个路径上。</p>
<h2>覆盖率怎么看：别把行覆盖当目标</h2>
<p>覆盖率有用，但会误导。行覆盖高，不代表断言有效。一个测试执行了所有行，却没断言关键结果，覆盖率仍然漂亮。团队把覆盖率当 KPI，容易写“执行型测试”：跑一遍，不断言，或者只断言不为空。</p>
<p>更实用的指标组合：关键模块分支覆盖、变异测试存活率、缺陷回归测试数量、测试套件时长、flake 率。变异测试会故意改代码，看测试能否抓住。PIT 是 Java 生态常用工具：<a href="https://pitest.org/">PIT Mutation Testing</a>。Stryker 支持 JavaScript/TypeScript 等语言：<a href="https://stryker-mutator.io/">Stryker Mutator</a>。变异测试跑得慢，适合关键模块定期跑，不必全仓每次跑。</p>
<p>覆盖率设门槛要谨慎。新代码覆盖率门槛比全仓总覆盖率更有意义。核心支付、权限、计价模块可以要求高。UI 胶水代码、配置类不必一刀切。门槛是为了防止倒退，不是为了制造数字游戏。</p>
<h2>可测试性设计：测试写不顺，先改设计</h2>
<p>测试难写，常常是设计在报警。构造函数里 new 数据库连接，静态方法读系统时间，业务逻辑里直接发 HTTP，单例到处取依赖。这些写法让测试只能上重型容器，或者干脆不测。可测试性不是测试团队的事，是代码结构的事。</p>
<p>几个低成本改法。依赖从构造函数传入。时间、随机、IO 封装成接口。纯计算从流程里抽出来。大类拆小。静态工具类少碰全局状态。领域逻辑别绑框架注解。端口适配器结构天然好测，核心逻辑不依赖外部细节。</p>
<p>依赖注入不必上框架。构造函数传参就够了。看一个可测试的时钟边界：</p>
<pre><code class="language-java">public interface TimeProvider {
    Instant now();
}
</code></pre>
<pre><code class="language-java">public class CouponService {
    private final TimeProvider timeProvider;

    public CouponService(TimeProvider timeProvider) {
        this.timeProvider = timeProvider;
    }

    public boolean isExpired(Instant expiresAt) {
        return !timeProvider.now().isBefore(expiresAt);
    }
}
</code></pre>
<p>生产实现用系统时钟。测试实现用固定时间。业务代码不知道测试存在。这个边界让测试稳定，也让时间语义集中。</p>
<h2>测试代码也要维护</h2>
<p>测试代码不是一次性脚本。它会跟着业务改，会被复制，会成为文档。测试里的重复、魔法值、脆弱选择器、过度 Mock，都会变成维护成本。团队评审代码时，测试文件也要看。看命名，看断言，看隔离，看失败信息。</p>
<p>测试数据构建器能减少重复。比如订单测试需要很多字段，构建器给默认值：</p>
<pre><code class="language-java">public final class OrderBuilder {
    private String id = &quot;order-default&quot;;
    private int totalCents = 1000;
    private String status = &quot;CREATED&quot;;

    public static OrderBuilder anOrder() {
        return new OrderBuilder();
    }

    public OrderBuilder withId(String id) {
        this.id = id;
        return this;
    }

    public OrderBuilder withTotalCents(int totalCents) {
        this.totalCents = totalCents;
        return this;
    }

    public OrderBuilder withStatus(String status) {
        this.status = status;
        return this;
    }

    public Order build() {
        return new Order(id, totalCents, status);
    }
}
</code></pre>
<p>测试只写关心的字段：</p>
<pre><code class="language-java">Order order = OrderBuilder.anOrder()
    .withStatus(&quot;PAID&quot;)
    .build();
</code></pre>
<p>构建器别藏逻辑。它只负责造数据。默认值要合理。不要用随机值，除非测试就是测随机。随机测试失败难复现，除非打印种子。</p>
<h2>常见争议：私有方法、数据库、断言日志</h2>
<p>私有方法要不要测？通常不直接测。私有方法是实现细节。测公共行为。私有方法复杂到必须单独测，说明它可能该抽成独立类。抽出来有名字，有边界，测试自然。不要为了测私有方法用反射。反射测试绑死实现，重构就红。</p>
<p>数据库要不要 Mock？单元测试里不连数据库。仓库接口可以用 Fake。集成测试里用真实数据库或 Testcontainers。别用 Mock 数据库驱动去测 SQL。那测的是 Mock 配置，不是 SQL。SQL 方言、事务、约束、索引问题都测不出来。</p>
<p>断言日志吗？通常不。日志是运维观测，不是业务契约。测试断言日志格式会很脆。需要验证审计事件时，把审计写成领域事件或返回值，再断言事件。日志框架测试留给极少数基础设施测试。</p>
<p>异常测试只断言抛异常够吗？不够。至少断言类型。关键错误码或消息也断言。别断言完整堆栈。堆栈是实现细节。错误消息要稳定，最好由错误码承载语义。</p>
<h2>一个完整点的例子：从需求到测试分层</h2>
<p>需求：会员下单时，库存足够才扣减库存；库存不足返回业务错误；同一订单重复提交不能重复扣减。这个需求拆三层测。</p>
<p>单元测试测领域规则。库存足够、库存不足、重复订单。用 Fake 仓库和固定时钟。集成测试测仓库的原子扣减 SQL。E2E 测一个关键下单旅程。三层各司其职。</p>
<p>领域服务：</p>
<pre><code class="language-java">public class PlaceOrderHandler {
    private final InventoryRepository inventory;
    private final OrderRepository orders;

    public PlaceOrderHandler(InventoryRepository inventory, OrderRepository orders) {
        this.inventory = inventory;
        this.orders = orders;
    }

    public Result place(String orderId, String sku, int quantity) {
        if (orders.exists(orderId)) {
            return Result.duplicate();
        }
        if (quantity &lt;= 0) {
            return Result.invalidQuantity();
        }
        if (!inventory.tryReserve(sku, quantity)) {
            return Result.outOfStock();
        }
        orders.save(orderId, sku, quantity);
        return Result.success();
    }
}
</code></pre>
<p>单元测试用 Fake：</p>
<pre><code class="language-java">import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

class PlaceOrderHandlerTest {

    @Test
    void returnsOutOfStockWhenReservationFails() {
        FakeInventory inventory = new FakeInventory();
        FakeOrders orders = new FakeOrders();
        PlaceOrderHandler handler = new PlaceOrderHandler(inventory, orders);

        Result result = handler.place(&quot;o-1&quot;, &quot;sku-1&quot;, 2);

        assertThat(result).isEqualTo(Result.outOfStock());
        assertThat(orders.contains(&quot;o-1&quot;)).isFalse();
    }

    @Test
    void returnsDuplicateBeforeTouchingInventory() {
        FakeInventory inventory = new FakeInventory();
        FakeOrders orders = new FakeOrders();
        orders.save(&quot;o-1&quot;, &quot;sku-1&quot;, 1);
        PlaceOrderHandler handler = new PlaceOrderHandler(inventory, orders);

        Result result = handler.place(&quot;o-1&quot;, &quot;sku-1&quot;, 1);

        assertThat(result).isEqualTo(Result.duplicate());
        assertThat(inventory.reserveCalls()).isZero();
    }
}
</code></pre>
<p>这里断言了“重复订单不碰库存”。这是业务规则，不是实现细节。Fake 记录调用次数是为了验证规则，可以接受。Fake 本身要简单，别造一个迷你数据库。</p>
<p>集成测试测 <code>tryReserve</code> 的并发和安全。比如库存 1，两个并发请求只能成功一个。这类测试用真实数据库事务和约束。E2E 只测一条正常下单和一条库存不足提示。数量少，价值高。</p>
<h2>团队落地清单</h2>
<p>写测试前看一遍清单。测试是否快？是否独立？是否可重复？失败是否自动判定？是否及时覆盖了行为？命名是否说人话？断言是否具体？有没有 <code>sleep</code>？有没有真实网络？有没有共享状态？Mock 是否只在边界？测试数据是否稳定？失败信息是否够定位？</p>
<p>评审测试时问三个问题。这个测试保护哪个需求？失败时能否一眼知道原因？重构实现后它会不会无意义地红？三个问题能挡掉大量低价值测试。</p>
<p>CI 也要配合。单元测试任务设时长告警。flake 测试单独统计。失败重试要记录，不要静默。E2E 夜间跑，结果进看板。覆盖率看趋势，不看单点。关键模块加变异测试。测试目录和任务边界清楚。新人第一天能跑通单元测试。</p>
<h2>收尾</h2>
<p>FIRST 管的是单个测试的质量。测试金字塔管的是整套测试的组合。两个一起用，反馈快，定位准，维护成本可控。单元测试不是写给覆盖率工具看的，是写给下一次改代码的人看的。测试名、断言、失败信息，都是沟通。代码示例里的写法可以直接搬，但别搬形式。先想清楚行为边界，再决定用 Fake、Stub 还是 Mock。测试写得像业务场景，团队才愿意维护。测试套件跑得够快，大家才会真的去跑。</p>