<h1>集成测试与端到端测试：测试金字塔的中间层怎么填</h1>
<p>测试金字塔被说烂了。真正难的不是画图，是中间那层到底放什么。</p>
<p>很多团队嘴上认金字塔，落地时只剩两拨测试：一堆单元测试，少量端到端测试。中间层空着。上线前靠人点，出事后再补 E2E。这个结构看起来像金字塔，实际像哑铃。哑铃型测试套件反馈慢、定位难、维护贵，最后大家开始怀疑测试本身。</p>
<p>中间层不是“比单元大一点、比 E2E 小一点”的模糊地带。它有明确职责：验证真实边界上的协作。数据库、HTTP、消息队列、第三方接口、前端数据层、组件组合，这些地方最容易藏 bug，也最值得用集成测试兜住。</p>
<p>Martin Fowler 的测试金字塔强调：越往上，测试越慢、越贵、越不稳定，数量应减少。这个判断今天仍然成立。问题在于很多人把“少写 E2E”理解成“只写单元测试”，把集成测试跳过去了（来源：<a href="https://martinfowler.com/articles/practical-test-pyramid.html">The Practical Test Pyramid</a>）。</p>
<p>Google Testing Blog 那篇经典文章更直接：别把大量端到端测试当成质量保险。E2E 覆盖用户路径有价值，但它不是定位工具，也不适合承担所有组合验证（来源：<a href="https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html">Just Say No to More End-to-End Tests</a>）。中间层要接住这些组合验证。</p>
<p>我先给结论：中间层按风险填，不按技术名词填。每个服务边界问三个问题：这里出错概率高不高？出错后用户感知强不强？定位成本高不高？三个问题都“高”，就该有集成测试。</p>
<h2>先把三个层级说清楚</h2>
<p>单元测试验证一个小的逻辑单元。对象可以隔离，依赖可以替身。它快，定位准，适合算法、状态转换、边界条件、错误分支。它不证明数据库 SQL 写对了，也不证明 HTTP 路由和序列化没打架。</p>
<p><br>https://jm.ijxzvm.cn/
<br>https://jm.axznbh.cn/
<br>https://jm.xzruck.cn/
<br>https://jm.oxzdpn.cn/
<br>https://jm.iisxzf.cn/
<br>https://nc.ijxzvm.cn/
<br>https://nc.axznbh.cn/
<br>https://nc.xzruck.cn/
<br>https://nc.oxzdpn.cn/
<br>https://nc.iisxzf.cn/
<br>https://rs.ijxzvm.cn/
<br>https://rs.axznbh.cn/
<br>https://rs.xzruck.cn/
<br>https://rs.oxzdpn.cn/
<br>https://rs.iisxzf.cn/
<br>https://vi.ijxzvm.cn/
<br>https://vi.axznbh.cn/
<br>https://vi.xzruck.cn/
<br>https://vi.oxzdpn.cn/
<br>https://vi.iisxzf.cn/
<br>https://zy.ijxzvm.cn/
<br>https://zy.axznbh.cn/
<br>https://zy.xzruck.cn/
<br>https://zy.oxzdpn.cn/
<br>https://zy.iisxzf.cn/
<br>https://do.ijxzvm.cn/
<br>https://do.axznbh.cn/
<br>https://do.xzruck.cn/
<br>https://do.oxzdpn.cn/
<br>https://do.iisxzf.cn/
<br>https://he.ijxzvm.cn/
<br>https://he.axznbh.cn/
<br>https://he.xzruck.cn/
<br>https://he.oxzdpn.cn/
<br>https://he.iisxzf.cn/
<br>https://lu.ijxzvm.cn/
<br>https://lu.axznbh.cn/
<br>https://lu.xzruck.cn/
<br>https://lu.oxzdpn.cn/
<br>https://lu.iisxzf.cn/
<br>https://pk.ijxzvm.cn/
<br>https://pk.axznbh.cn/
<br>https://pk.xzruck.cn/
<br>https://pk.oxzdpn.cn/
<br>https://pk.iisxzf.cn/
<br>https://lj.ijxzvm.cn/
<br>https://lj.axznbh.cn/
<br>https://lj.xzruck.cn/
<br>https://lj.oxzdpn.cn/
<br>https://lj.iisxzf.cn/
<br>https://pz.ijxzvm.cn/
<br>https://pz.axznbh.cn/
<br>https://pz.xzruck.cn/
<br>https://pz.oxzdpn.cn/
<br>https://pz.iisxzf.cn/
<br>https://tp.ijxzvm.cn/
<br>https://tp.axznbh.cn/
<br>https://tp.xzruck.cn/
<br>https://tp.oxzdpn.cn/
<br>https://tp.iisxzf.cn/
<br>https://xf.ijxzvm.cn/
<br>https://xf.axznbh.cn/
<br>https://xf.xzruck.cn/
<br>https://xf.oxzdpn.cn/
<br>https://xf.iisxzf.cn/
<br>https://bv.ijxzvm.cn/
<br>https://bv.axznbh.cn/
<br>https://bv.xzruck.cn/
<br>https://bv.oxzdpn.cn/
<br>https://bv.iisxzf.cn/
<br>https://fl.ijxzvm.cn/
<br>https://fl.axznbh.cn/
<br>https://fl.xzruck.cn/
<br>https://fl.oxzdpn.cn/
<br>https://fl.iisxzf.cn/
<br>https://jb.ijxzvm.cn/
<br>https://jb.axznbh.cn/
<br>https://jb.xzruck.cn/
<br>https://jb.oxzdpn.cn/
<br>https://jb.iisxzf.cn/
<br>https://nr.ijxzvm.cn/
<br>https://nr.axznbh.cn/
<br>https://nr.xzruck.cn/
<br>https://nr.oxzdpn.cn/
<br>https://nr.iisxzf.cn/
<br>https://rh.ijxzvm.cn/
<br>https://rh.axznbh.cn/
<br>https://rh.xzruck.cn/
<br>https://rh.oxzdpn.cn/
<br>https://rh.iisxzf.cn/
<br>https://vy.ijxzvm.cn/
<br>https://vy.axznbh.cn/
<br>https://vy.xzruck.cn/
<br>https://vy.oxzdpn.cn/
<br>https://vy.iisxzf.cn/
<br>https://zo.ijxzvm.cn/
<br>https://zo.axznbh.cn/
<br>https://zo.xzruck.cn/
<br>https://zo.oxzdpn.cn/
<br>https://zo.iisxzf.cn/
<br>https://ce.ijxzvm.cn/
<br>https://ce.axznbh.cn/
<br>https://ce.xzruck.cn/
<br>https://ce.oxzdpn.cn/
<br>https://ce.iisxzf.cn/
<br>https://gu.ijxzvm.cn/
<br>https://gu.axznbh.cn/
<br>https://gu.xzruck.cn/
<br>https://gu.oxzdpn.cn/
<br>https://gu.iisxzf.cn/
<br>https://ct.ijxzvm.cn/
<br>https://ct.axznbh.cn/
<br>https://ct.xzruck.cn/
<br>https://ct.oxzdpn.cn/
<br>https://ct.iisxzf.cn/
<br>https://gj.ijxzvm.cn/
<br>https://gj.axznbh.cn/
<br>https://gj.xzruck.cn/
<br>https://gj.oxzdpn.cn/
<br>https://gj.iisxzf.cn/
<br>https://kz.ijxzvm.cn/
<br>https://kz.axznbh.cn/
<br>https://kz.xzruck.cn/
<br>https://kz.oxzdpn.cn/
<br>https://kz.iisxzf.cn/
<br>https://op.ijxzvm.cn/
<br>https://op.axznbh.cn/
<br>https://op.xzruck.cn/
<br>https://op.oxzdpn.cn/
<br>https://op.iisxzf.cn/
<br>https://sf.ijxzvm.cn/
<br>https://sf.axznbh.cn/
<br>https://sf.xzruck.cn/
<br>https://sf.oxzdpn.cn/
<br>https://sf.iisxzf.cn/
<br>https://wv.ijxzvm.cn/
<br>https://wv.axznbh.cn/
<br>https://wv.xzruck.cn/
<br>https://wv.oxzdpn.cn/
<br>https://wv.iisxzf.cn/
<br>https://al.ijxzvm.cn/
<br>https://al.axznbh.cn/
<br>https://al.xzruck.cn/
<br>https://al.oxzdpn.cn/
<br>https://al.iisxzf.cn/
<br>https://eb.ijxzvm.cn/
<br>https://eb.axznbh.cn/
<br>https://eb.xzruck.cn/
<br>https://eb.oxzdpn.cn/
<br>https://eb.iisxzf.cn/
<br>https://ir.ijxzvm.cn/
<br>https://ir.axznbh.cn/
<br>https://ir.xzruck.cn/
<br>https://ir.oxzdpn.cn/
<br>https://ir.iisxzf.cn/
<br>https://mh.ijxzvm.cn/
<br>https://mh.axznbh.cn/
<br>https://mh.xzruck.cn/
<br>https://mh.oxzdpn.cn/
<br>https://mh.iisxzf.cn/
<br>https://gr.ijxzvm.cn/
<br>https://gr.axznbh.cn/
<br>https://gr.xzruck.cn/
<br>https://gr.oxzdpn.cn/
<br>https://gr.iisxzf.cn/
<br>https://cc.ijxzvm.cn/
<br>https://cc.axznbh.cn/
<br>https://cc.xzruck.cn/
<br>https://cc.oxzdpn.cn/
<br>https://cc.iisxzf.cn/
<br>https://ym.ijxzvm.cn/
<br>https://ym.axznbh.cn/
<br>https://ym.xzruck.cn/
<br>https://ym.oxzdpn.cn/
<br>https://ym.iisxzf.cn/
<br>https://ys.ijxzvm.cn/
<br>https://ys.axznbh.cn/
<br>https://ys.xzruck.cn/
<br>https://ys.oxzdpn.cn/
<br>https://ys.iisxzf.cn/
<br>https://ci.ijxzvm.cn/
<br>https://ci.axznbh.cn/
<br>https://ci.xzruck.cn/
<br>https://ci.oxzdpn.cn/
<br>https://ci.iisxzf.cn/
<br>https://gy.ijxzvm.cn/
<br>https://gy.axznbh.cn/
<br>https://gy.xzruck.cn/
<br>https://gy.oxzdpn.cn/
<br>https://gy.iisxzf.cn/
<br>https://ko.ijxzvm.cn/
<br>https://ko.axznbh.cn/
<br>https://ko.xzruck.cn/
<br>https://ko.oxzdpn.cn/
<br>https://ko.iisxzf.cn/
<br>https://oe.ijxzvm.cn/
<br>https://oe.axznbh.cn/
<br>https://oe.xzruck.cn/
<br>https://oe.oxzdpn.cn/
<br>https://oe.iisxzf.cn/集成测试验证多个真实组件协作。它允许使用真实数据库、真实 HTTP 栈、真实消息中间件，或者至少使用行为一致的替身。它不追求覆盖全部用户旅程，追求验证边界契约和关键组合。</p>
<p>端到端测试从用户入口走到系统出口。浏览器、网关、服务、数据库、外部依赖都可能参与。它最接近真实使用，也最贵、最慢、最容易受环境影响。它适合少量关键路径和跨系统冒烟。</p>
<p>Kent C. Dodds 提过 Testing Trophy，把“集成测试”放在收益最高的位置。这个观点有争议，但它提醒了一件事：用户真正感知的是组件协作，不是孤立函数（来源：<a href="https://kentcdodds.com/blog/the-testing-trophy-and-testing-classification">The Testing Trophy and Testing Classifications</a>）。中间层填得好，单元测试和 E2E 都会轻很多。</p>
<h2>集成测试到底测什么</h2>
<p>集成测试不是“把单元测试放到 Docker 里跑”。它要验证协作行为。比如仓储层把领域对象映射成表记录，API 层把请求体映射成命令，消息消费者把事件反序列化成业务动作。这些映射和协议最容易在重构时断掉。</p>
<p>我通常把集成测试分成四类：数据库集成、服务内 API 集成、服务间契约集成、前端数据与组件集成。四类不需要等量，按系统形态分配。后端重数据库和 API，前端重页面状态和接口替身，微服务重契约。</p>
<p>数据库集成测试要跑真实 SQL。内存数据库能骗过很多语法差异。PostgreSQL 的 JSONB、窗口函数、事务隔离、约束行为，SQLite 替不了。用 Testcontainers 拉起真实数据库，跑完销毁，成本可控（来源：<a href="https://testcontainers.com/guides/">Testcontainers Guides</a>）。</p>
<p>服务内 API 集成测试要经过路由、中间件、参数校验、序列化、异常处理。只测 service 层会漏掉“字段名写错”“状态码不对”“鉴权中间件顺序错”这类问题。FastAPI、Spring Boot、Express 都提供测试客户端，能用较低成本覆盖真实 HTTP 栈（来源：<a href="https://fastapi.tiangolo.com/tutorial/testing/">FastAPI Testing</a>）。</p>
<p>服务间契约测试解决“消费者以为有，提供者其实没有”。微服务里最常见的故障不是代码逻辑错，是字段删了、类型变了、默认值改了。Pact 这类契约测试把消费者期望固化成契约，提供者验证契约，能提前拦住不兼容变更（来源：<a href="https://docs.pact.io/">Pact Documentation</a>）。</p>
<p>前端集成测试不是拿真实浏览器跑全站。它验证页面组件、数据获取、加载态、错误态、用户交互的组合。Testing Library 的原则是“测试越接近用户使用方式越好”，这句话很适合中间层：别测组件内部状态，测用户看到什么、能做什么（来源：<a href="https://testing-library.com/docs/guiding-principles">Testing Library Guiding Principles</a>）。</p>
<h2>端到端测试该保留多少</h2>
<p>E2E 不该背所有质量指标。它该背“关键旅程是否还通”。登录、下单、支付、退款、权限切换、核心报表导出，这些路径值得保留。每条路径尽量短，测试数据可造，断言明确。</p>
<p>Playwright 的最佳实践提到：测试要独立、可并行、避免依赖前一个测试的状态，优先使用面向用户的定位器。这个建议对 E2E 尤其重要。E2E 一旦有顺序依赖，失败原因会变得像谜语（来源：<a href="https://playwright.dev/docs/best-practices">Playwright Best Practices</a>）。</p>
<p>E2E 的数量控制可以用“旅程清单”做。不是按页面数量，也不是按接口数量。列用户真正会完成的业务结果，选高价值、高频率、高故障成本的路径。十条以内往往够用，复杂系统可以多一些，但每条都要有明确 owner。</p>
<p>E2E 的断言要少而硬。别在一条测试里检查十几个字段、五张页面、三种角色。路径越长，失败定位越难。把长路径拆成几条短旅程，或者把中间状态放到集成测试里验证。</p>
<p>E2E 的数据准备要独立。靠生产快照、靠共享测试库、靠人工点出来的数据，都会把测试变成玄学。用 API 造数、用数据库 seed、用测试专用端点，都比“先跑一遍注册流程”稳。测试专用端点要严格隔离环境，别把后门开到生产。</p>
<h2>中间层的填充顺序</h2>
<p>第一步填数据库边界。所有手写 SQL、ORM 复杂查询、事务逻辑、唯一约束、软删除、多租户过滤，都值得有集成测试。这里出 bug，用户看到的是数据错乱，修复成本高。</p>
<p>第二步填 API 边界。每个对外接口至少有一条正常路径和一条关键错误路径。重点测鉴权、参数校验、幂等、分页、错误码、序列化格式。不要把所有字段组合都测一遍，测契约和风险点。</p>
<p>第三步填服务间契约。消费者驱动契约适合跨团队接口。不是所有接口都要上 Pact，核心依赖、频繁变更、跨团队协作的接口优先。内部小服务用同一套代码库，契约测试可以轻一些。</p>
<p>第四步填前端关键组合。页面级集成测试覆盖加载、成功、空状态、错误、重试、权限不足。表单覆盖校验、提交、重复提交、服务端错误映射。组件库本身用单元测试，页面组合用集成测试。</p>
<p>第五步补 E2E 关键旅程。不要先写 E2E 再往下拆。先让中间层把边界守住，E2E 只做最后确认。这样 E2E 失败时，大概率是真集成问题，不是测试数据或环境抖动。</p>
<h2>代码示例：后端数据库与 API 集成测试</h2>
<p>下面用 FastAPI + SQLAlchemy + PostgreSQL Testcontainers 做一个后端集成测试示例。目标不是展示框架用法，是展示“真实数据库 + 真实 HTTP 栈”的最小闭环。pytest fixture 可以管理容器生命周期，减少重复启动成本（来源：<a href="https://docs.pytest.org/en/stable/how-to/fixtures.html">pytest fixtures</a>）。</p>
<pre><code class="language-python"># app/db.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
import os

DATABASE_URL = os.getenv(&quot;DATABASE_URL&quot;, &quot;postgresql+psycopg://app:app@localhost:5432/app&quot;)

engine = create_engine(DATABASE_URL, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)
Base = declarative_base()
</code></pre>
<pre><code class="language-python"># app/models.py
from sqlalchemy import Column, Integer, String, Numeric, DateTime, func
from app.db import Base

class Order(Base):
    __tablename__ = &quot;orders&quot;

    id = Column(Integer, primary_key=True)
    customer_id = Column(Integer, nullable=False, index=True)
    status = Column(String(32), nullable=False, default=&quot;pending&quot;)
    amount = Column(Numeric(12, 2), nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
</code></pre>
<pre><code class="language-python"># app/main.py
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel, Field
from sqlalchemy.orm import Session
from sqlalchemy import select
from app.db import SessionLocal
from app.models import Order

app = FastAPI()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

class OrderCreate(BaseModel):
    customer_id: int
    amount: float = Field(gt=0)

class OrderOut(BaseModel):
    id: int
    customer_id: int
    amount: float
    status: str

    class Config:
        from_attributes = True

@app.post(&quot;/orders&quot;, response_model=OrderOut, status_code=201)
def create_order(payload: OrderCreate, db: Session = Depends(get_db)):
    order = Order(customer_id=payload.customer_id, amount=payload.amount)
    db.add(order)
    db.commit()
    db.refresh(order)
    return order

@app.get(&quot;/orders/{order_id}&quot;, response_model=OrderOut)
def get_order(order_id: int, db: Session = Depends(get_db)):
    order = db.get(Order, order_id)
    if not order:
        raise HTTPException(status_code=404, detail=&quot;order not found&quot;)
    return order
</code></pre>
<pre><code class="language-python"># tests/conftest.py
import pytest
from testcontainers.postgres import PostgresContainer
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from fastapi.testclient import TestClient

from app.db import Base
from app.main import app, get_db

@pytest.fixture(scope=&quot;session&quot;)
def postgres():
    with PostgresContainer(&quot;postgres:16-alpine&quot;) as pg:
        yield pg

@pytest.fixture(scope=&quot;session&quot;)
def engine(postgres):
    url = postgres.get_connection_url().replace(&quot;postgresql+psycopg2&quot;, &quot;postgresql+psycopg&quot;)
    eng = create_engine(url)
    Base.metadata.create_all(eng)
    yield eng
    Base.metadata.drop_all(eng)
    eng.dispose()

@pytest.fixture()
def db_session(engine):
    TestingSession = sessionmaker(bind=engine, autoflush=False, autocommit=False)
    session = TestingSession()
    try:
        yield session
    finally:
        session.rollback()
        session.close()

@pytest.fixture()
def client(db_session):
    def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
</code></pre>
<pre><code class="language-python"># tests/test_orders_integration.py
def test_create_order_persists_and_returns_contract(client, db_session):
    res = client.post(&quot;/orders&quot;, json={&quot;customer_id&quot;: 42, &quot;amount&quot;: 99.5})
    assert res.status_code == 201

    body = res.json()
    assert body[&quot;customer_id&quot;] == 42
    assert body[&quot;amount&quot;] == 99.5
    assert body[&quot;status&quot;] == &quot;pending&quot;

    row = db_session.execute(
        &quot;select customer_id, amount, status from orders where id = :id&quot;,
        {&quot;id&quot;: body[&quot;id&quot;]},
    ).one()
    assert row.customer_id == 42
    assert float(row.amount) == 99.5
    assert row.status == &quot;pending&quot;

def test_create_order_rejects_non_positive_amount(client):
    res = client.post(&quot;/orders&quot;, json={&quot;customer_id&quot;: 42, &quot;amount&quot;: 0})
    assert res.status_code == 422

def test_get_missing_order_returns_404(client):
    res = client.get(&quot;/orders/999999&quot;)
    assert res.status_code == 404
    assert res.json()[&quot;detail&quot;] == &quot;order not found&quot;
</code></pre>
<p>这段代码覆盖了三件事：HTTP 路由和校验、ORM 写入真实 PostgreSQL、响应契约。它没有覆盖前端，也没有覆盖支付网关。那不是这层测试的职责。</p>
<p>写这类测试时，我建议每个测试自己清理数据，或者用事务回滚。共享数据库状态会让测试顺序变成隐形依赖。测试能并行跑，才算真正可维护。</p>
<h2>代码示例：前端页面集成测试</h2>
<p>前端中间层最容易走两个极端：只测纯函数，或者所有事情都丢给 E2E。页面集成测试在两者之间。它渲染真实组件树，用 MSW 替换网络边界，验证加载、成功、错误和用户交互。MSW 的好处是拦截发生在网络层，组件不需要知道测试存在（来源：<a href="https://mswjs.io/docs/">MSW Documentation</a>）。</p>
<pre><code class="language-tsx">// src/OrderPage.tsx
import { useEffect, useState } from &quot;react&quot;;

type Order = {
  id: number;
  customerId: number;
  amount: number;
  status: string;
};

export function OrderPage({ orderId }: { orderId: number }) {
  const [order, setOrder] = useState&lt;Order | null&gt;(null);
  const [error, setError] = useState&lt;string | null&gt;(null);
  const [loading, setLoading] = useState(true);

  useEffect(() =&gt; {
    let cancelled = false;
    setLoading(true);
    setError(null);

    fetch(`/api/orders/${orderId}`)
      .then(async (res) =&gt; {
        if (!res.ok) throw new Error(res.status === 404 ? &quot;订单不存在&quot; : &quot;加载失败&quot;);
        return res.json();
      })
      .then((data) =&gt; {
        if (!cancelled) setOrder(data);
      })
      .catch((err) =&gt; {
        if (!cancelled) setError(err.message);
      })
      .finally(() =&gt; {
        if (!cancelled) setLoading(false);
      });

    return () =&gt; {
      cancelled = true;
    };
  }, [orderId]);

  if (loading) return &lt;p&gt;加载中...&lt;/p&gt;;
  if (error) return &lt;p role=&quot;alert&quot;&gt;{error}&lt;/p&gt;;
  if (!order) return &lt;p&gt;暂无订单&lt;/p&gt;;

  return (
    &lt;section&gt;
      &lt;h1&gt;订单 #{order.id}&lt;/h1&gt;
      &lt;p&gt;金额：{order.amount}&lt;/p&gt;
      &lt;p&gt;状态：{order.status}&lt;/p&gt;
    &lt;/section&gt;
  );
}
</code></pre>
<pre><code class="language-tsx">// src/OrderPage.test.tsx
import { render, screen } from &quot;@testing-library/react&quot;;
import { http, HttpResponse } from &quot;msw&quot;;
import { setupServer } from &quot;msw/node&quot;;
import { OrderPage } from &quot;./OrderPage&quot;;

const server = setupServer();

beforeAll(() =&gt; server.listen({ onUnhandledRequest: &quot;error&quot; }));
afterEach(() =&gt; server.resetHandlers());
afterAll(() =&gt; server.close());

test(&quot;展示订单详情&quot;, async () =&gt; {
  server.use(
    http.get(&quot;/api/orders/7&quot;, () =&gt;
      HttpResponse.json({ id: 7, customerId: 42, amount: 99.5, status: &quot;pending&quot; })
    )
  );

  render(&lt;OrderPage orderId={7} /&gt;);

  expect(await screen.findByRole(&quot;heading&quot;, { name: /订单 #7/ })).toBeInTheDocument();
  expect(screen.getByText(&quot;金额：99.5&quot;)).toBeInTheDocument();
  expect(screen.getByText(&quot;状态：pending&quot;)).toBeInTheDocument();
});

test(&quot;404 时展示明确错误&quot;, async () =&gt; {
  server.use(
    http.get(&quot;/api/orders/7&quot;, () =&gt; new HttpResponse(null, { status: 404 }))
  );

  render(&lt;OrderPage orderId={7} /&gt;);

  expect(await screen.findByRole(&quot;alert&quot;)).toHaveTextContent(&quot;订单不存在&quot;);
});
</code></pre>
<p>这类测试不启动浏览器，不依赖后端，不碰数据库。它验证组件组合和网络边界。用户体验相关的可访问性查询优先于 <code>data-testid</code>，因为这样测试更接近真实使用。Testing Library 的查询优先级文档写得很清楚，角色、标签、文本优先（来源：<a href="https://testing-library.com/docs/queries/about/#priority">Testing Library Queries</a>）。</p>
<h2>代码示例：服务间契约测试</h2>
<p>微服务团队常争论“接口测试谁来写”。消费者写契约，提供者验证契约，责任就清楚了。下面是一个简化 Pact 消费者测试。真实项目里契约要发布到 Broker，提供者在 CI 中验证。</p>
<pre><code class="language-ts">// tests/order-client.pact.test.ts
import { PactV3, MatchersV3 } from &quot;@pact-foundation/pact&quot;;
import { OrderClient } from &quot;../src/OrderClient&quot;;

const { like, integer, decimal } = MatchersV3;

const provider = new PactV3({
  consumer: &quot;web-checkout&quot;,
  provider: &quot;order-service&quot;,
  dir: &quot;./pacts&quot;,
});

test(&quot;获取订单详情&quot;, async () =&gt; {
  provider
    .given(&quot;订单 7 存在&quot;)
    .uponReceiving(&quot;查询订单 7&quot;)
    .path(&quot;/orders/7&quot;)
    .method(&quot;GET&quot;)
    .willRespondWith({
      status: 200,
      headers: { &quot;Content-Type&quot;: &quot;application/json&quot; },
      body: {
        id: integer(7),
        customerId: integer(42),
        amount: decimal(99.5),
        status: like(&quot;pending&quot;),
      },
    });

  await provider.executeTest(async (mockServer) =&gt; {
    const client = new OrderClient(mockServer.url);
    const order = await client.getOrder(7);

    expect(order.id).toBe(7);
    expect(order.customerId).toBe(42);
    expect(order.status).toBe(&quot;pending&quot;);
  });
});
</code></pre>
<p>契约测试不是替代 API 集成测试。它验证消费者和提供者对消息格式的理解一致。真实数据库行为、鉴权、限流、网络错误，还需要 API 集成测试和 E2E 补位。</p>
<p>Pact 文档里反复强调消费者驱动：契约来自消费者真实需求，不是提供者单方面生成。这个方向能减少“提供者加了一堆字段，消费者一个不用”的浪费（来源：<a href="https://docs.pact.io/getting_started/how_pact_works">Pact Consumer Driven Contract Testing</a>）。</p>
<h2>代码示例：精简端到端测试</h2>
<p>E2E 只留关键旅程。下面这条 Playwright 测试覆盖“游客下单”最短路径。数据通过 API 准备，页面只做用户动作。断言只检查业务结果，不检查所有样式和中间状态。</p>
<pre><code class="language-ts">// e2e/checkout.spec.ts
import { test, expect } from &quot;@playwright/test&quot;;

test(&quot;游客可以完成下单&quot;, async ({ page, request }) =&gt; {
  const seed = await request.post(&quot;/api/test/seed/order&quot;, {
    data: { sku: &quot;SKU-001&quot;, quantity: 1, price: 99.5 },
  });
  expect(seed.ok()).toBeTruthy();
  const { orderId } = await seed.json();

  await page.goto(`/checkout/${orderId}`);
  await page.getByRole(&quot;button&quot;, { name: &quot;提交订单&quot; }).click();

  await expect(page.getByRole(&quot;heading&quot;, { name: &quot;下单成功&quot; })).toBeVisible();
  await expect(page.getByText(`订单号：${orderId}`)).toBeVisible();
});
</code></pre>
<p>这条测试短，失败时容易判断是下单流程断了，不是某个字段颜色不对。Playwright 的最佳实践建议避免测试间共享状态，优先使用用户可见定位器，这条测试按这个思路写（来源：<a href="https://playwright.dev/docs/best-practices">Playwright Best Practices</a>）。</p>
<p>E2E 里最危险的东西是“聪明等待”。固定 <code>sleep</code> 会让套件变慢且不稳定。等可观察状态：元素可见、响应完成、URL 变化。Playwright 的自动等待已经处理大多数场景，别自己加随机延迟。</p>
<h2>测试数据是中间层的地基</h2>
<p>集成测试失败，很多时候不是代码错，是数据错。共享测试库、手工维护 fixture、生产脱敏快照，短期省事，长期制造 flaky。测试数据要可编程、可隔离、可重复。</p>
<p>后端集成测试优先用事务回滚或每测试独立 schema。Testcontainers 每个测试会话一个容器，测试之间清理表。并行跑时，每个 worker 独立数据库或独立 schema。不要所有测试共用一个库还指望稳定。</p>
<p>前端集成测试用 MSW 造响应。每个测试只声明自己需要的网络行为，未处理的请求直接报错。这个策略能防止“测试悄悄打到真实接口”。MSW 的 <code>onUnhandledRequest: &quot;error&quot;</code> 值得默认打开（来源：<a href="https://mswjs.io/docs/network-behavior/rest">MSW Network Behavior</a>）。</p>
<p>E2E 测试数据用 API 造。不要通过 UI 造数，UI 造数会把被测流程和准备流程绑在一起。造数接口要限制在测试环境，带鉴权，能清理。测试结束后删数据，或者用一次性租户隔离。</p>
<h2>环境与依赖怎么收口</h2>
<p>集成测试需要真实依赖，但不该依赖“某台测试服务器”。服务器环境不可控，版本漂移，网络抖动，排查成本高。能容器化的依赖尽量容器化：数据库、Redis、消息队列、S3 兼容存储。</p>
<p>第三方支付、短信、邮件这类外部服务，用沙箱或契约替身。沙箱稳定就接沙箱，不稳定就做本地 fake server。fake server 要验证请求格式，不能只返回 200。否则测试通过，线上请求字段错了。</p>
<p>服务间集成测试尽量在 CI 里跑。本地开发可以只跑受影响模块，提交后跑全量中间层。CI 环境要固定镜像版本，固定数据库版本，固定时区。时区问题在集成测试里非常常见。</p>
<p>测试环境要和应用环境同构。容器镜像、运行时版本、环境变量加载方式尽量一致。差异越大，测试通过越不代表能上线。</p>
<h2>CI 分层与反馈速度</h2>
<p>测试套件要分层跑。单元测试每次提交跑，集成测试按影响范围跑，E2E 在合并前或发布前跑。所有测试都塞进一个流水线，反馈会慢到没人看。</p>
<p>一个实用分层：提交阶段跑单元测试和快速契约测试；合并请求阶段跑服务内集成测试和前端页面集成测试；主干合并后跑跨服务契约验证；发布前跑关键 E2E。慢测试不必每次提交都跑，但要每天跑、合并前跑。</p>
<p>集成测试要能并行。数据库隔离、端口随机、测试数据独立，缺一个都会让并行变成互相踩脚。Testcontainers 支持随机端口，测试客户端从容器读取实际地址。不要硬编码 5432。</p>
<p>CI 里保留失败现场。容器日志、请求响应、数据库查询结果、Playwright trace，都要能下载。集成测试失败没有现场，排查时间会翻倍。</p>
<h2>Flaky 不是测试的宿命</h2>
<p>E2E 和集成测试容易 flaky，原因通常不是“测试本身不稳定”，是依赖状态不可控。随机端口冲突、共享数据库、异步消息未消费、动画未结束、测试顺序依赖，这些都能修。</p>
<p>先分类再修。偶发超时，查等待策略和依赖延迟。固定顺序才过，查共享状态。本地过 CI 不过，查环境差异。不要用重试掩盖问题。重试可以临时止血，但要有清理计划。</p>
<p>Playwright 的 trace、视频、截图对定位 E2E 抖动很有用。后端集成测试要记录容器日志和 SQL。前端集成测试要记录未处理请求。把失败信息做进测试报告，别让工程师靠猜。</p>
<h2>中间层的评审清单</h2>
<p>评审集成测试时，我看五件事。测试是否经过真实边界？断言是否验证业务结果？数据是否隔离？失败是否能定位？运行时间是否可接受？</p>
<p>经过真实边界，指该用数据库就用数据库，该走 HTTP 就走 HTTP。用 mock 替掉所有依赖，测出来的是单元测试，不是集成测试。</p>
<p>断言验证业务结果，指别只断言“没抛异常”。订单创建成功，要检查数据库记录和响应契约。错误路径要检查错误码和用户可见消息。</p>
<p>数据隔离，指测试能单独跑、能并行跑、能重复跑。共享状态是 flaky 的温床。</p>
<p>失败定位，指测试名、断言消息、日志能指向具体边界。一个测试覆盖十个边界，失败后还得人工二分，不划算。</p>
<p>运行时间，指单个集成测试别拖到几十秒。容器启动放会话级，测试内只做业务操作。慢查询和外部沙箱要单独标记。</p>
<h2>常见反模式</h2>
<p>第一种反模式：所有东西都 mock。测试跑得飞快，线上一集成全是问题。mock 应该用在不可控外部依赖，不是用来逃避真实边界。</p>
<p>第二种反模式：所有东西都 E2E。测试套件半小时起步，失败原因像侦探小说。E2E 只该覆盖关键旅程，不该覆盖每个字段校验。</p>
<p>第三种反模式：集成测试依赖共享测试环境。今天有人改了测试数据，明天全组红。环境要可重建，数据要可编程。</p>
<p>第四种反模式：契约测试只测 happy path。字段缺失、类型变化、错误码变化才是契约测试的高价值区。消费者不关心的字段别硬塞进契约。</p>
<p>第五种反模式：测试专用后门开到生产。造数接口、重置接口、跳过鉴权开关，必须环境隔离。测试便利不能换生产风险。</p>
<h2>一个落地路线</h2>
<p>第一周，列边界清单。数据库查询、对外 API、跨服务依赖、前端页面组合，各列十个高风险点。别一上来追求全覆盖。</p>
<p>第二周，搭一个后端集成测试样板。Testcontainers + 测试客户端 + 数据清理。选一个核心服务跑通，让团队看到反馈速度和定位能力。</p>
<p>第三周，搭一个前端页面集成测试样板。MSW + Testing Library，覆盖加载、成功、错误三个状态。把未处理请求设为失败。</p>
<p>第四周，选一条跨团队接口做契约测试。消费者写契约，提供者 CI 验证。先跑通一条，再扩展。</p>
<p>第五周，精简 E2E。保留关键旅程，删掉重复覆盖和长路径。把数据准备改成 API 造数。</p>
<p>之后按季度看指标：集成测试数量、平均运行时间、flaky 率、逃逸缺陷分布。指标不是为了考核，是为了决定下一块中间层填哪里。</p>
<h2>最后几句编辑建议</h2>
<p>中间层不是越多越好。它也有成本。每个集成测试都要维护环境、数据、依赖版本。填之前问一句：这个边界出错，现有测试能不能发现？能，就别重复。</p>
<p>测试金字塔不是宗教。系统形态不同，比例不同。前端重的产品，页面集成测试会多。微服务重的系统，契约测试会多。数据密集型系统，数据库集成测试会多。比例可以变，原则不变：真实边界要有测试，关键旅程要有确认，反馈速度要能支撑开发节奏。</p>
<p>别把 E2E 当万能保险，也别把单元测试当遮羞布。中间层填好了，测试套件才像金字塔，不像哑铃。</p>