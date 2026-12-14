<h1>开源许可证怎么选：MIT、Apache 2.0、GPL 的工程差异与落地清单</h1>
<p>开源许可证不是仓库角落的装饰文件。它决定别人能不能商用、能不能闭源分发、改了代码要不要回馈、专利怎么处理、商标能不能用。MIT、Apache 2.0、GPL 是最常见的三类选择。很多争论停在“自由”和“不自由”的口号上，真正落地时，程序员更该关心分发方式、依赖链、专利风险、合规成本和商业边界。</p>
<p>本文从工程视角拆这三类许可证。不是法律意见。涉及融资、诉讼、大额商业合同、专利谈判，找律师。普通项目做许可证选择，先把技术事实和分发事实讲清楚，再谈法律条款。</p>
<p>开源许可证要满足开放源代码定义。自由再分发、源码可得、允许修改和衍生作品，是基本门槛。许可证不是“公开源码”的同义词。公开仓库只代表代码可见，不代表授权复制、修改、分发。没有许可证，默认保留所有权利。（来源：<a href="https://opensource.org/osd">Open Source Initiative - The Open Source Definition</a>）</p>
<h2>先看法律默认值：没有许可证，不等于随便用</h2>
<p>版权法默认站在作者一边。你写下一段代码，版权归你。别人复制、修改、分发，需要你授权。GitHub 上公开仓库，别人能看到代码，能提 issue，能 fork 到自己的账号，但商用、闭源分发、放进产品，仍然需要许可证授权。README 里写一句“欢迎使用”不够稳。仓库根目录放 LICENSE 文件，包元数据写清楚许可证标识，才适合工程协作。</p>
<p>许可证是版权人给出的附加权限。你遵守条件，授权有效。你违反条件，授权可能终止。MIT 没有像 Apache 2.0、GPLv3 那样写很细的终止和修复条款，但版权侵权风险仍然存在。Apache 2.0 有明确的专利诉讼终止机制。GPLv3 有终止后的修复窗口。不同许可证的“违约后果”不一样，工程上不能只看权限列表。</p>
<p>机器可读标识很重要。SPDX 标识符让扫描工具、包管理器、CI 能识别许可证。<code>MIT</code>、<code>Apache-2.0</code>、<code>GPL-3.0-only</code>、<code>GPL-3.0-or-later</code> 这些写法比“BSD 风格”“GPL 随便哪个版本”可靠。源码文件头写 SPDX，包元数据写 license 字段，发布产物带 LICENSE 和 NOTICE，三件事一起做，后面省很多沟通。（来源：<a href="https://spdx.dev/ids/">SPDX License List</a>）</p>
<h2>MIT：短、低摩擦、专利和商标要另想办法</h2>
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
<br>https://oe.iisxzf.cn/MIT 许可证很短。核心授权很宽：使用、复制、修改、合并、发布、分发、再许可、销售。条件只有一个关键点：所有副本或实质部分里保留版权声明和许可声明。软件按“原样”提供，不担保。允许闭源分发。允许商用。允许改完不开源。对库、命令行工具、示例代码、希望别人快速接入的项目，MIT 的摩擦最小。</p>
<p>MIT 没有明示专利授权。它也没有商标授权。代码作者不因为用了 MIT 就保证不侵犯第三方专利，也不保证贡献者不会拿专利起诉你。很多公司愿意接受 MIT 依赖，因为合规动作简单。专利敏感型项目要额外做专利审查，不能把 MIT 当成专利安全标签。MIT 文本要求保留版权和许可声明，二进制分发也要检查安装包、镜像、容器里有没有带 LICENSE。（来源：<a href="https://opensource.org/license/mit">MIT License | Open Source Initiative</a>）</p>
<p>MIT 与 GPL 兼容。MIT 代码可以并入 GPL 项目，整体按 GPL 分发。反过来不成立。GPL 代码不能因为放进 MIT 项目就变成 MIT。这个方向别搞反。MIT 项目引入 GPL 依赖，整个分发物可能受 GPL 约束。许可证兼容性要看最终分发形态，不是看仓库根目录写了什么。（来源：<a href="https://www.gnu.org/licenses/license-list.html">GNU License List</a>）</p>
<h3>MIT 许可证文本示例</h3>
<pre><code class="language-text">MIT License

Copyright (c) 2025 Example Authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the &quot;Software&quot;), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED &quot;AS IS&quot;, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
</code></pre>
<h3>MIT 源码文件头示例</h3>
<pre><code class="language-c">// SPDX-License-Identifier: MIT
// Copyright (c) 2025 Example Authors
</code></pre>
<h3>MIT 包元数据示例</h3>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;example-lib&quot;,
  &quot;version&quot;: &quot;1.0.0&quot;,
  &quot;license&quot;: &quot;MIT&quot;
}
</code></pre>
<p>MIT 适合“我希望别人别因为许可证问题犹豫”的项目。它也适合公司内部工具开源、示例仓库、SDK 包装层。它不适合把专利保护写进授权、要求修改回馈、要求网络服务公开源码的项目。想要这些，换许可证，别在 MIT 后面加一堆奇怪附加条款。附加条款可能让许可证不再标准，扫描工具和下游法务都会头疼。</p>
<h2>Apache 2.0：宽松许可加专利语言，企业更熟</h2>
<p>Apache 2.0 也是宽松许可证。允许商用、修改、分发、闭源衍生。它比 MIT 长很多。关键差异在专利、商标、NOTICE、修改声明和终止条款。Apache 2.0 明确给每个贡献者授予专利许可，覆盖该贡献者贡献中必然被其专利侵权的部分。它还写了专利诉讼终止：如果你对项目或贡献者提起专利诉讼，指控相关代码侵犯专利，Apache 2.0 授予你的专利许可可能终止。企业法务熟悉这套语言，所以基础设施项目、SDK、平台型开源项目常用 Apache 2.0。</p>
<p>Apache 2.0 不授予商标许可。你可以说“基于 Apache 2.0 许可的某某项目”，不能暗示 Apache 基金会或原项目给你背书。项目名称、Logo 使用看商标政策。分发时保留 LICENSE，保留 NOTICE 文件（如果原项目有），在修改过的文件里加显著修改声明。NOTICE 不是许可证正文，不能拿 NOTICE 增加限制。NOTICE 是归属和声明汇总，不是 EULA。（来源：<a href="https://www.apache.org/licenses/LICENSE-2.0">Apache License, Version 2.0</a>）</p>
<p>Apache 2.0 与 GPLv3 兼容。Apache 2.0 代码可以并入 GPLv3 项目，整体按 GPLv3 分发。Apache 2.0 与 GPLv2 不兼容。这个组合在嵌入式、老项目、双许可证项目里经常踩坑。GPLv2-only 项目引入 Apache 2.0 代码，法律上风险高。GPLv2-or-later 项目可能可以通过选择 GPLv3 解决一部分问题，但要看项目实际声明和所有版权人授权。（来源：<a href="https://www.apache.org/licenses/GPL-compatibility.html">Apache Foundation - GPL Compatibility</a>）</p>
<p>Apache 2.0 的合规成本比 MIT 高。发布二进制要带 LICENSE、NOTICE、第三方声明。修改文件要标出来。NOTICE 要汇总。专利条款要看贡献者专利。商标使用要审。很多公司愿意承担这些成本，因为专利语言和终止机制清楚，法务审查路径成熟。</p>
<h3>Apache 2.0 源码文件头示例</h3>
<pre><code class="language-c">/*
 * Copyright 2025 Example Authors
 *
 * Licensed under the Apache License, Version 2.0 (the &quot;License&quot;);
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an &quot;AS IS&quot; BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
// SPDX-License-Identifier: Apache-2.0
</code></pre>
<h3>Apache 2.0 NOTICE 示例</h3>
<pre><code class="language-text">Example Project
Copyright 2025 Example Authors

This product includes software developed at Example Corp.
</code></pre>
<h3>Apache 2.0 包元数据示例</h3>
<pre><code class="language-toml">[package]
name = &quot;example-service&quot;
version = &quot;0.1.0&quot;
license = &quot;Apache-2.0&quot;
</code></pre>
<p>Apache 2.0 适合基础库、云原生组件、企业开源、需要明确专利授权的项目。它也适合“公司愿意开源，但法务要看到专利条款”的场景。不适合“我完全不想管 NOTICE 和修改声明”的小工具。小工具用 MIT 更省事。团队没有合规流程，先上 Apache 2.0 再补流程，发布后容易漏 NOTICE。</p>
<h2>GPL：copyleft 不是口号，分发触发义务</h2>
<p>GPL 是 copyleft 许可证。它允许使用、修改、分发，但分发衍生作品时，接收者必须拿到同等权利。分发目标代码时，要提供对应源码。修改要标明。许可证不能附加额外限制。GPLv3 还包含专利授权、反规避、安装信息、终止修复等条款。GPLv2 和 GPLv3 差异很大，不能笼统说“GPL”。写清楚 <code>GPL-2.0-only</code>、<code>GPL-2.0-or-later</code>、<code>GPL-3.0-only</code>、<code>GPL-3.0-or-later</code>。</p>
<p>GPL 的义务通常由“分发”触发。公司内部部署、内部修改、内部使用，一般不构成对外分发。对外发布二进制、卖设备、发容器镜像、提供下载，就可能触发源码提供义务。SaaS 场景要小心。普通 GPLv3 不因为网络用户使用就要求公开服务端源码。AGPL 增加了网络交互条款：如果用户通过网络与修改版程序交互，要提供对应源码。做 SaaS 又不想公开修改，别随便引入 AGPL。（来源：<a href="https://www.gnu.org/licenses/gpl-3.0.html">GNU General Public License v3.0</a>）</p>
<p>GPL 允许商业使用。卖软件、卖支持、卖服务、收分发费用都可以。限制的是闭源分发衍生作品。你不能把 GPL 代码改一改，闭源卖二进制，还不提供源码。你可以双许可证：社区版 GPL，商业版另签商业许可。前提是版权集中或贡献者授权足够。没有 CLA，社区贡献的版权分散在贡献者手里，双许可会很麻烦。</p>
<p>链接边界是工程争议点。静态链接、动态链接、插件、内核模块，法律判断不只看技术加载方式。FSF 的立场偏严格：与 GPL 代码结合形成单一作品，通常要按 GPL 分发。动态链接不等于自动安全。不同法域、不同法院、不同事实，结论可能不同。工程上不要把“动态链接”当免死金牌。需要宽松链接，考虑 LGPL。LGPL 允许更宽松地链接，但有修改库、提供源码、允许重链接等条件。（来源：<a href="https://www.gnu.org/licenses/lgpl-3.0.html">GNU LGPL v3.0</a>）</p>
<p>GPLv3 有安装信息要求。把 GPLv3 软件装进用户产品，用户要能替换修改后的版本。锁死的引导程序、签名校验、硬件限制可能触发问题。GPLv2 没有同款安装信息条款，但不同设备、不同分发方式仍有其他合规点。嵌入式项目选 GPLv2 还是 GPLv3，不只看代码复用，还要看设备更新策略、签名密钥、保修条款。</p>
<h3>GPLv3 源码文件头示例</h3>
<pre><code class="language-c">/*
 * Copyright (C) 2025 Example Authors
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see &lt;https://www.gnu.org/licenses/&gt;.
 */
// SPDX-License-Identifier: GPL-3.0-or-later
</code></pre>
<h3>GPL 源码包示例</h3>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

VERSION=&quot;1.0.0&quot;
PKG=&quot;example-${VERSION}&quot;

rm -rf &quot;dist/${PKG}&quot; &quot;dist/${PKG}-source.tar.gz&quot;
mkdir -p &quot;dist/${PKG}&quot;

cp -R src Makefile LICENSE README.md &quot;dist/${PKG}/&quot;
tar -C dist -czf &quot;dist/${PKG}-source.tar.gz&quot; &quot;${PKG}&quot;
sha256sum &quot;dist/${PKG}-source.tar.gz&quot; &gt; &quot;dist/${PKG}-source.tar.gz.sha256&quot;
</code></pre>
<h3>GPL 包元数据示例</h3>
<pre><code class="language-toml">[package]
name = &quot;example-tool&quot;
version = &quot;1.0.0&quot;
license = &quot;GPL-3.0-or-later&quot;
</code></pre>
<p>GPL 适合“我希望修改回馈社区”的项目。也适合“项目本身是公共基础设施，不想被闭源厂商拿走只改不分”的场景。AGPL 适合“网络服务也要回馈”的项目。LGPL 适合“库希望被更广泛链接，但库本身修改要回馈”的项目。GPL 不适合“我想让所有人随便闭源商用”的项目。许可证和商业目标冲突，改许可证，不要靠口头解释。</p>
<h2>三类许可证的关键差异</h2>
<table>
<thead>
<tr>
<th>维度</th>
<th>MIT</th>
<th>Apache 2.0</th>
<th>GPLv3</th>
</tr>
</thead>
<tbody>
<tr>
<td>商用</td>
<td>允许</td>
<td>允许</td>
<td>允许</td>
</tr>
<tr>
<td>闭源分发衍生作品</td>
<td>允许</td>
<td>允许</td>
<td>通常不允许，衍生作品要按 GPL</td>
</tr>
<tr>
<td>源码披露</td>
<td>不要求</td>
<td>不要求</td>
<td>分发目标代码时要求对应源码</td>
</tr>
<tr>
<td>专利授权</td>
<td>无明示</td>
<td>有明示，含终止条款</td>
<td>有明示，含贡献者专利许可</td>
</tr>
<tr>
<td>商标授权</td>
<td>无</td>
<td>无</td>
<td>无</td>
</tr>
<tr>
<td>NOTICE</td>
<td>不要求</td>
<td>有 NOTICE 要保留</td>
<td>无 Apache 式 NOTICE 要求</td>
</tr>
<tr>
<td>修改声明</td>
<td>不要求</td>
<td>要求标明修改</td>
<td>要求标明修改和日期</td>
</tr>
<tr>
<td>与 GPLv3 兼容</td>
<td>可以并入</td>
<td>可以并入 GPLv3</td>
<td>本身</td>
</tr>
<tr>
<td>与 GPLv2 兼容</td>
<td>可以并入</td>
<td>通常不兼容</td>
<td>GPLv2 与 GPLv3 不同</td>
</tr>
</tbody>
</table>
<p>这张表只能做初筛。实际项目要看依赖树、分发方式、链接方式、专利组合、商标政策。Apache 2.0 与 GPLv2 的兼容问题很常见。MIT 与 GPL 兼容，不代表 MIT 项目引入 GPL 依赖后还能整体按 MIT 分发。GPLv3 与 GPLv2 之间也不是自动兼容。GPLv2-only 代码和 GPLv3 代码混合，风险高。（来源：<a href="https://www.gnu.org/licenses/license-list.html">GNU License List</a>）</p>
<h2>场景选择：别从许可证名字出发，从分发事实出发</h2>
<p>个人维护的小库、小工具、示例代码，MIT 最省沟通成本。使用者不想读长文，法务也不想为一个小依赖开长会。MIT 保留版权和许可声明即可。专利敏感型库可以选 Apache 2.0。不要既想要 MIT 的短，又想要 Apache 的专利语言，然后在 MIT 后面加专利条款。非标准许可证会让下游犹豫。</p>
<p>公司开源基础设施、SDK、云原生组件，Apache 2.0 常见。专利授权、商标条款、NOTICE 机制都成熟。企业法务看到 Apache 2.0 知道怎么审。项目要维护 NOTICE，发布物要带 LICENSE。贡献者要签 CLA 或 DCO。DCO 是开发者原创证书，不代表版权转让。双许可、商业版、专利池，需要 CLA 或贡献者许可协议。没有版权集中，后面换许可证很难。</p>
<p>希望修改回馈的项目，GPLv3 是直接选择。希望网络服务回馈，AGPL。希望库被闭源软件链接，同时库修改要回馈，LGPL。嵌入式设备选 GPLv2 还是 GPLv3，先看设备能否让用户替换软件。GPLv3 安装信息条款会影响锁机策略。GPLv2 项目多，历史依赖多，兼容性更复杂。Linux 内核是 GPLv2-only 生态，许可证规则写得很细。内核模块、BPF、固件、用户态工具，边界不一样。（来源：<a href="https://www.kernel.org/doc/html/latest/process/license-rules.html">Linux Kernel License Rules</a>）</p>
<p>插件生态看宿主许可证。GPL 宿主项目的插件，法律上可能被认定与宿主结合。动态加载不自动改变结论。LGPL 宿主、Apache 宿主、MIT 宿主，插件许可证选择空间不同。SDK 发布者要在文档里写清楚“客户端代码用什么许可证”“示例代码用什么许可证”“生成的产物是否受许可证影响”。别让用户猜。</p>
<p>SaaS 项目要分清 GPL 和 AGPL。普通 GPL 服务端程序，不分发二进制，通常不触发源码提供义务。AGPL 把网络交互纳入。公司内部系统给员工用，和对外提供网络服务，事实不同。把 AGPL 代码放进对外 SaaS，修改版可能要对网络用户提供源码。外包交付、客户私有部署、容器镜像分发，也会改变分发事实。</p>
<p>文档和代码分开。文档常用 CC BY 4.0、CC BY-SA 4.0、CC0。软件许可证不是文档许可证。代码示例可以单独标 MIT。仓库里既有代码又有文档，最好分目录、分许可证文件。README 写清楚哪个目录适用哪个许可证。扫描工具按文件识别，混合许可证要能机器读。</p>
<h2>工程落地：许可证文件、SPDX、NOTICE、源码包</h2>
<p>第一步，仓库根目录放 <code>LICENSE</code>。许可证正文不要改。版权人、年份、项目名放在版权声明里。不要在 MIT 正文里塞公司广告。第二步，源码文件头写 SPDX。第三步，包元数据写 license。第四步，发布物带 LICENSE、NOTICE、第三方声明。第五步，CI 检查。第六步，发布前人工复核。</p>
<p>MIT 项目检查版权声明和许可声明是否随二进制分发。Apache 2.0 项目检查 NOTICE 是否保留、修改文件是否标明、第三方 NOTICE 是否汇总。GPL 项目检查源码包、构建脚本、依赖许可证、安装信息、书面要约或网络下载地址。AGPL 项目检查网络用户获取源码的入口。LGPL 项目检查库修改、源码提供、重链接条件。</p>
<h3>包元数据示例：Node.js、Rust、Maven、Python</h3>
<pre><code class="language-json">{
  &quot;name&quot;: &quot;example-frontend&quot;,
  &quot;version&quot;: &quot;1.0.0&quot;,
  &quot;license&quot;: &quot;Apache-2.0&quot;
}
</code></pre>
<pre><code class="language-toml">[package]
name = &quot;example-core&quot;
version = &quot;0.1.0&quot;
license = &quot;MIT OR Apache-2.0&quot;
</code></pre>
<pre><code class="language-xml">&lt;licenses&gt;
  &lt;license&gt;
    &lt;name&gt;Apache License, Version 2.0&lt;/name&gt;
    &lt;url&gt;https://www.apache.org/licenses/LICENSE-2.0&lt;/url&gt;
    &lt;distribution&gt;repo&lt;/distribution&gt;
  &lt;/license&gt;
&lt;/licenses&gt;
</code></pre>
<pre><code class="language-toml">[project]
name = &quot;example-python&quot;
version = &quot;1.0.0&quot;
license = &quot;MIT&quot;
</code></pre>
<h3>CI 检查 SPDX 头的脚本示例</h3>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail

bad=0

while IFS= read -r -d '' f; do
  case &quot;$f&quot; in
    *.c|*.h|*.cc|*.cpp|*.go|*.rs|*.py|*.js|*.ts|*.java|*.kt)
      ;;
    *)
      continue
      ;;
  esac

  if ! head -n 8 &quot;$f&quot; | grep -q &quot;SPDX-License-Identifier:&quot;; then
    echo &quot;missing SPDX header: $f&quot;
    bad=1
  fi
done &lt; &lt;(find . -type f -print0)

exit &quot;$bad&quot;
</code></pre>
<h3>发布检查清单示例</h3>
<pre><code class="language-text">[ ] LICENSE 文件存在，正文未改
[ ] 源码文件头有 SPDX
[ ] 包元数据 license 字段正确
[ ] 二进制包内带 LICENSE
[ ] Apache 2.0 项目保留 NOTICE
[ ] 修改过的 Apache 2.0 文件标明修改
[ ] GPL 项目提供对应源码
[ ] AGPL 项目提供网络源码入口
[ ] 第三方依赖许可证已扫描
[ ] 发布物不含未知许可证文件
[ ] 商标和 Logo 使用已复核
[ ] 法务或合规负责人已确认
</code></pre>
<p>许可证扫描工具能省时间，不能替代判断。扫描器识别文件头、包元数据、许可证文本。它不判断链接边界、专利诉讼风险、商标使用、商业合同。CI 里跑 ScanCode、REUSE、FOSSA、Snyk 之类工具，做第一道筛。人工复核做第二道。发布 GPL 二进制，源码包和构建脚本要能复现。发布 Apache 2.0 二进制，NOTICE 要能对应版本。发布 MIT 库，LICENSE 不能只放在 GitHub 页面，要进 npm 包、Maven 包、容器镜像。（来源：<a href="https://reuse.software/">REUSE Software</a>）</p>
<h2>常见误区：许可证选择里的坑</h2>
<p>仓库没写许可证，不等于“随便用”。公开源码只给看，不给复制分发。README 写“MIT”可能被解释为许可声明，但工程上不如 LICENSE 文件清晰。公司开源项目走法务流程，别让工程师在 README 里随手补一句。</p>
<p>MIT 改成 Apache 2.0，不是改文件名。需要版权人同意。多作者项目，每个贡献者都可能持有版权。没有 CLA，换许可证很难。GPL 改 MIT 更难。许可证变更要保留历史版本，发布公告，更新包元数据。</p>
<p>Apache 2.0 的 NOTICE 不是可选装饰。原项目有 NOTICE，分发时要保留。修改文件要标明。NOTICE 不能增加额外限制。不要把公司广告、附加条款塞进 NOTICE 当成许可证条件。商标使用另看政策。项目名、Logo、域名、官方背书，不是 Apache 2.0 自动授予的权利。（来源：<a href="https://www.apache.org/foundation/marks/">Apache Foundation Trademark Policy</a>）</p>
<p>GPL 不等于“不能卖钱”。GPL 允许收费分发。源码提供义务和收费不冲突。你可以卖二进制、卖支持、卖托管。你不能阻止接收者再分发。GPLv3 终止条款有修复机制，但违约后不处理，风险仍在。GPLv2-only 和 GPLv3 代码混合，兼容性要先查。Apache 2.0 与 GPLv2 不兼容，是常见雷区。</p>
<p>动态链接不是许可证漏洞。FSF 对 GPL 链接的解释偏严格。法院不按 FSF FAQ 判案，但项目方、下游法务、基金会政策会参考。工程上把“动态链接所以没事”当结论，风险高。需要明确边界，选 LGPL，或者做架构隔离，或者找律师出意见。AGPL 的“网络交互”也不是只看有没有 HTTP。要看用户是否通过网络与修改版程序交互。</p>
<p>“GPL 传染整个服务器”是夸张说法。GPL 义务围绕分发和衍生作品。内部使用、内部部署、不分发，通常不触发源码公开。对外分发容器镜像、设备、安装包，事实变了。SaaS 用 GPLv3，通常不要求公开服务端源码；用 AGPL，要求不同。别把不同许可证混成一句“GPL 都传染”。</p>
<p>“MIT 没有风险”也不对。MIT 没有专利明示。专利持有人可能另有专利。MIT 有免责条款，但免责条款不能排除所有责任，具体法域看法律。商标不授权。质量不担保。安全漏洞不担保。许可证解决版权授权，不解决产品责任、出口管制、数据合规。</p>
<h2>一个实用的选择顺序</h2>
<p>先问五个问题。代码是否对外分发二进制？是否允许别人闭源分发衍生作品？项目是否涉及专利？是否提供网络服务？是否要求修改回馈？答案清楚，许可证范围就窄了。</p>
<p>个人库、小工具、示例代码：MIT。企业基础设施、SDK、专利敏感型项目：Apache 2.0。要求修改回馈：GPLv3。要求网络服务回馈：AGPL。库要求修改回馈但允许更宽松链接：LGPL。嵌入式锁机策略敏感：先看 GPLv3 安装信息，再决定 GPLv2 或 GPLv3。双许可和商业版：先做 CLA 和版权梳理。</p>
<p>还是不确定，做一张依赖许可证表。列出直接依赖、传递依赖、分发方式、链接方式、是否修改、是否带 NOTICE、是否含专利条款。把 GPLv2-only、Apache 2.0、AGPL 标红。发布前让法务看红项。不要等客户发律师函再补课。</p>
<p>许可证是产品设计的一部分。它影响社区采用、商业合作、法务审查、发布流程。MIT 换 Apache 2.0，不只是多一个 NOTICE。Apache 2.0 换 GPL，不只是多一个源码包。GPL 换 AGPL，可能改变整个 SaaS 商业模式。选之前把分发事实写下来，选之后把合规动作自动化。代码可以快速迭代，许可证承诺不能随便回滚。</p>