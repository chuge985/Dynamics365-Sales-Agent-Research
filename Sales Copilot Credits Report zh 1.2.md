Ran terminal command: node -e "for(const [e,t] of [[334,1379],[2827,1724]]){let a=.80,b=1.30;const sum=(q,i,n)=>Array.from({length:n},(_,k)=>q**(i+k)).reduce((x,y)=>x+y,0);for(let n=0;n<100;n++){let q=(a+b)/2;if(sum(q,37,23)/sum(q,0,37)<t/e)a=q;else b=q;}let q=(a+b)/2,m=e*q**59/sum(q,0,37);console.log({q,year:q**12-1,current:m,monthDelta:m-m/q,yearDelta:m-m/q**12,change:(t/23)/(e/37)-1, midCAGR:((t/23)/(e/37))**.4-1})}"

## 1. 每月初始 Credits 是不是 2,310,000？

**按租户权益计算，是；按单个生产环境的实际可用余额计算，不一定。** 如果 160 个 Sales Premium 许可和 86 个容量包均在同一租户生效，且权益已到账，则计算如下：

| 容量来源 | 计算 | 每月 Credits |
|---|---:|---:|
| Dynamics 365 Sales Premium 许可附带额度 | 160 × 1,000 | 160,000 |
| 单独采购的 Copilot Credit Capacity Packs | 86 × 25,000 | 2,150,000 |
| **租户每月权益合计** | **160,000 + 2,150,000** | **2,310,000** |

因此，报告中建议区分两个指标：**“占单独采购容量的比例”用 2,150,000 作分母；“占租户月度总权益的比例”用 2,310,000 作分母。** 不建议直接写“生产环境每月初始余额为 2,310,000”，因为部分容量可能分配给 DEV、其他环境或服务。生产环境实际可用量应以管理中心为准。

微软官方依据：[Sales Premium 定价与每席额度](https://www.microsoft.com/en-us/dynamics-365/products/sales/pricing) · [Sales 许可附带 Credits 的分配与月度重置](https://learn.microsoft.com/en-us/dynamics365/sales/faq-licenses-storage#faqs-about-copilot-credits-bundled-with-specific-dynamics-365-sales-licenses) · [查看环境容量和消耗](https://learn.microsoft.com/en-us/power-platform/admin/manage-copilot-studio-copilot-credits-capacity)。

## 2. 用现有生产数据估算年增长率和月增长率

你的质疑是有依据的：**如果目的是用同一个增长率解释整个五年的 Lead 数据，20% 确实太低。** 之前的 20% 是用于最近 23 个月的预算假设，不是对五年历史的拟合结果。

但有一个关键区别：**9 条是更早 37 个月的月均值，不是恰好两年前某个月的实际值；60 条是最近 23 个月的月均值，也不是当前月的实际值或下限。** 所以 \(9\times1.2^2=12.96\) 的算术没错，但不能直接用这两个均值当作相隔两年的起点和终点。更合适的方法是找一个增长率，让它**同时还原两段期间的累计记录数**。

### 第一步：确定数据能直接证明的变化

沿用此前的口径，把五年近似为 **60 个月**，拆成较早 **37 个月**和最近 **23 个月**。假设两组数据的截止日和记录筛选条件相同。

| 对象 | 较早 37 个月 | 最近 23 个月 | 两段月均水平变化 |
|---|---:|---:|---:|
| Lead | (1,713 − 1,379) ÷ 37 = **9.03 条/月** | 1,379 ÷ 23 = **59.96 条/月** | **+564.19%**，后期约为前期的 **6.64 倍** |
| Opportunity | (4,551 − 1,724) ÷ 37 = **76.41 条/月** | 1,724 ÷ 23 = **74.96 条/月** | **−1.90%**，两段基本持平 |

**+564.19% 和 −1.90% 是观测到的期间均值变化，不是年增长率。**

### 第二步：反推与两段数据一致的复合增长率

假设每个月的新增记录数按固定比例变化。设第一个月新增 \(a\) 条，每月增长倍数为 \(q\)。那么 60 个月的新增量依次为 \(a, aq, aq^2,\ldots,aq^{59}\)。

以 **Lead** 为例：

- 较早 37 个月合计：\(a(1+q+\cdots+q^{36})=334\)。
- 最近 23 个月合计：\(a(q^{37}+q^{38}+\cdots+q^{59})=1,379\)。
- 两式相除，消去未知的第一个月数量 \(a\)，求得 **\(q=1.07055485\)**。

由此得到：

| 指标 | Lead | Opportunity |
|---|---:|---:|
| 用于拟合的两段累计量 | 334 → 1,379 | 2,827 → 1,724 |
| **隐含月增长率** \(q-1\) | **+7.06%** | **−0.064%** |
| **隐含年化增长率** \(q^{12}-1\) | **+126.62%** | **−0.76%** |
| **模型估算的当前完整月新增量** \(aq^{59}\) | **114.82，约 115 条** | **74.43，约 74 条** |
| 当前月比上月约增减 | **+7.57 条** | **−0.05 条** |

### 第三步：如何用于预算

**如果你要的是“仅用客户历史数据推算，而不用行业的 20% 假设”，那么持续增长情景下的结果是：Lead 约 115 条/月，Opportunity 约 74 条/月。** Opportunity 若沿用 **75 条/月**做预算，差异仅约 1 条。真正影响预算的是 Lead。

但不建议将 **126.62%** 写成“客户实际年增长率”。现有数据同样支持另一种解释：例如客户在 2025 年扩大了 CRM 使用范围，Lead 月新增从约 9 条升至约 60 条，随后保持稳定。这种情况下，两段累计量几乎不变，但当前月会更接近 **60 条**，而不是 **115 条**。**两段汇总数据能证明业务记录量上了一个台阶，不能证明它是一次性上升还是持续复合增长。**

建议报告表述为：**“历史数据显示，近期 Lead 月均新增约 60 条，是较早期间的 6.64 倍。若按五年持续复合增长拟合，隐含月增速约 7.06%、年化增速约 126.62%，对应当前月约 115 条，可用于高增长容量测算。Opportunity 整体稳定，按每月约 75 条做预算。”** 要得到真正的实际同比，最少再从 CRM 提取两个数：**2024 年 12 月至 2025 年 11 月**和**2025 年 12 月至 2026 年 11 月**各自的新增量，再用“本期 ÷ 上期 − 1”计算。



Ran terminal command: @'
const n1=37,n2=23,T1=37,T2=60;
const cases={Lead:[334,1379],Opportunity:[2827,1724]};
for(const [name,[S1,S2]] of Object.entries(cases)){
 const s1t=(n1*(n1+1))/2; const s2t=(T1+1+T2)*(n2)/2;
 const b=((S2/n2)-(S1/n1))/(((T1+1+T2)/2)-((n1+1)/2));
 const a=S1/n1-b*((n1+1)/2);
 const currentLinear=a+b*T2;
 // log t fits block sums: solve A + B ln(t)
 const L1=Array.from({length:n1},(_,i)=>Math.log(i+1)).reduce((x,y)=>x+y,0);
 const L2=Array.from({length:n2},(_,i)=>Math.log(T1+i+1)).reduce((x,y)=>x+y,0);
 const B=(S2-(n2/n1)*S1)/(L2-(n2/n1)*L1); const A=(S1-B*L1)/n1; const currentLog=A+B*Math.log(T2);
 // exponential y_t=a*q^(t-1); solve q via bisection matching sums ratio
 let lo=name==='Lead'?1.000001:0.95,hi=name==='Lead'?1.2:1.05;
 const sums=q=>{let e=0,r=0;for(let t=1;t<=T2;t++){let y=q**(t-1);if(t<=n1)e+=y;else r+=y;}return r/e;};
 const target=S2/S1; for(let i=0;i<150;i++){let mid=(lo+hi)/2;if(sums(mid)<target)lo=mid;else hi=mid;} const q=(lo+hi)/2;
 const aE=S1/Array.from({length:n1},(_,i)=>q**i).reduce((x,y)=>x+y,0); const currentExp=aE*q**59;
 console.log(name,{linearIntercept:a,linearSlope:b,linearAt60:currentLinear, logA:A,logB:B,logAt60:currentLog, expQ:q, expMo:q-1, expAnnual:q**12-1, expAt60:currentExp, recentAvg:S2/n2, priorAvg:S1/n1});
}
'@ | node -

Ran terminal command: @'
const rows={
Lead:{log:68.96318175460738,linear:78.63066980023501,exp:114.8158834335471},
Opp:{log:74.70029295347521,linear:74.42526439482961,exp:74.43189880365476}}
const cowork=[1752960,3296480], packs=2150000,total=2310000;
for(const [model,opp] of [['log',rows.Opp.log],['linear',rows.Opp.linear],['exp',rows.Opp.exp]]){}
for(const model of ['log','linear','exp']) {const l=rows.Lead[model],o=rows.Opp[model],sqa=242.25*l,soa=20645+486*o,sales=sqa+soa+76800; const low=sales+cowork[0],high=sales+cowork[1]; console.log(model,{l,o,sqa,soa,sales,low,high,pctLowPacks:low/packs*100,pctHighPacks:high/packs*100,pctLowTotal:low/total*100,pctHighTotal:high/total*100,oneTime:low+6000});}
console.log('growth', Math.pow(1.0705548465011785,12)-1, (1.0705548465011785-1)*100, 1.266246064403505*100)
'@ | node -

Ran terminal command: @'
const sets={Lead:[334,1379],Opportunity:[2827,1724]};
for(const [n,[S1,S2]] of Object.entries(sets)){
 const N1=37,N2=23,mu1=S1/N1,mu2=S2/N2;
 const b=(mu2-mu1)/(48-19); // midpoints t19,48
 const a=mu1-b*19;
 const logSum1=Array.from({length:37},(_,i)=>Math.log(i+1)).reduce((x,y)=>x+y,0);
 const logSum2=Array.from({length:23},(_,i)=>Math.log(38+i)).reduce((x,y)=>x+y,0);
 const B=(S2-(23/37)*S1)/(logSum2-(23/37)*logSum1), A=(S1-B*logSum1)/37;
 let lo=n==='Lead'?1.000001:.9,hi=n==='Lead'?1.2:1.1;
 const ratio=q=>Array.from({length:23},(_,j)=>q**(37+j)).reduce((x,y)=>x+y,0)/Array.from({length:37},(_,j)=>q**j).reduce((x,y)=>x+y,0);
 for(let i=0;i<100;i++){let q=(lo+hi)/2;if(ratio(q)<S2/S1)lo=q;else hi=q;}
 const q=(lo+hi)/2, E=S1/Array.from({length:37},(_,j)=>q**j).reduce((x,y)=>x+y,0);
 console.log(n,{linear:a,b,y59:a+b*59,y60:a+b*60,logA:A,logB:B,y59log:A+B*Math.log(59),y60log:A+B*Math.log(60),monthlyLog:(A+B*Math.log(60))/(A+B*Math.log(59))-1,expA:E,q,annual:q**12-1,y59exp:E*q**58,y60exp:E*q**59,monthlyLinear:b,monthlyExp:q-1,earlyAvg:mu1,recentAvg:mu2});
}
'@ | node -

Ran terminal command: @'
const L={log:68.96318175460738,linear:78.63066980023501,exp:114.8158834335471};
const O={log:74.70029295347521,linear:74.42526439482961,exp:74.43189880365476};
for(const m of Object.keys(L)){let sqa=L[m]*242.25,opp=20645+486*O[m],sales=sqa+opp+76800,lo=sales+1752960,hi=sales+3296480;console.log(m,{sqa,opp,sales,lo,hi,pctLo:lo/2310000*100,pctHi:hi/2310000*100,overLo:lo-2310000,overHi:hi-2310000})}
const b=(59.95652173913044-9.027027027027026)/30; const int=9.027027027027026-b*19;console.log({linearslope:b,intercept:int,y59:int+b*59,y60:int+b*60,logy59:-105.11176505012915+42.51594953949402*Math.log(59),logy60:-105.11176505012915+42.51594953949402*Math.log(60),logdelta:(-105.11176505012915+42.51594953949402*Math.log(60))-(-105.11176505012915+42.51594953949402*Math.log(59))})
'@ | node -

Ran terminal command: @'
const sets={Lead:[334,1379],Opportunity:[2827,1724]};
for(const [n,[S1,S2]] of Object.entries(sets)){
 const L1=Array.from({length:37},(_,i)=>Math.log(i+1)).reduce((x,y)=>x+y,0);
 const L2=Array.from({length:23},(_,i)=>Math.log(38+i)).reduce((x,y)=>x+y,0);
 const B=(S2-(23/37)*S1)/(L2-(23/37)*L1), A=(S1-B*L1)/37;
 let lo=n==='Lead'?1.000001:.9,hi=n==='Lead'?1.2:1.1;
 const ratio=q=>Array.from({length:23},(_,j)=>q**(37+j)).reduce((x,y)=>x+y,0)/Array.from({length:37},(_,j)=>q**j).reduce((x,y)=>x+y,0);
 for(let i=0;i<100;i++){let q=(lo+hi)/2;if(ratio(q)<S2/S1)lo=q;else hi=q;} const q=(lo+hi)/2;
 const avg1=S1/37,avg2=S2/23,b=(avg2-avg1)/30,a=avg1-b*19;
 const e=S1/Array.from({length:37},(_,j)=>q**j).reduce((x,y)=>x+y,0);
 console.log(n,{L1,L2,A,B,log1:A+B*Math.log(1),log37:A+B*Math.log(37),log38:A+B*Math.log(38),log59:A+B*Math.log(59),log60:A+B*Math.log(60),logmonthly:(A+B*Math.log(60))/(A+B*Math.log(59))-1,linearA:a,linearB:b,linear60:a+b*60,expA:e,q,exp60:e*q**59,annual:q**12-1});
}
'@ | node -

Ran terminal command: @'
for(const c of [0,1,6,12,24,36]){let ret=[];for(const [n,S1,S2] of [['L',334,1379],['O',2827,1724]]){const X1=Array.from({length:37},(_,i)=>Math.log(i+1+c)).reduce((x,y)=>x+y,0);const X2=Array.from({length:23},(_,i)=>Math.log(38+i+c)).reduce((x,y)=>x+y,0);const b=(S2-(23/37)*S1)/(X2-(23/37)*X1),a=(S1-b*X1)/37;ret.push({n,a,b,y1:a+b*Math.log(1+c),y37:a+b*Math.log(37+c),y60:a+b*Math.log(60+c)});} console.log(c,ret)}
'@ | node -

Ran terminal command: @'
const cases=[['Low plateau',60,75],['Mid linear',78.6306698,74.4252644],['High exponential',114.8158834,74.4318988],['Log alternative',68.9631818,74.7002930]];for(const [n,l,o] of cases){const q=l*242.25,opp=20645+486*o,sales=q+opp+76800,cLow=sales+1752960,cHi=sales+3296480;console.log(n,{q,opp,sales,cLow,cHi,shareLow:cLow/2310000*100,shareHi:cHi/2310000*100,sharePaidLow:cLow/2150000*100,sharePaidHi:cHi/2150000*100,bufferCowork:2310000-sales,bufferCoworkWithOnce:2310000-sales-6000})}
'@ | node -

# Lead 与 Opportunity 月度业务量及 Credits 预算情景

## 结论摘要

现有数据**不能证明 Lead 每月按固定速度增加**。将数据分成“较早 37 个月”和“最近 23 个月”后，Lead 月均从 **9.03** 上升到 **59.96**。这说明记录量发生了明显变化，但汇总数据不能告诉我们变化是逐月增长，还是某个时期突然增加后趋于稳定。

建议用以下三个情景规划，而不是把其中一个当成真实预测：

| 情景 | Lead/月 | Opportunity/月 | 用途 |
|---|---:|---:|---|
| 低：近期水平持平 | **60** | **75** | 近期用量下限参考 |
| **中：线性趋势** | **79** | **74** | 建议的预算基准 |
| 高：持续指数增长 | **115** | **74** | Credits 容量压力测试 |

按中情景和之前的 Agent 配置，三项 Sales Agent 预计每月消耗约 **152,664 Credits**。加上 Cowork 估算的低用量端，总计约 **1,905,624 Credits/月**；若 Cowork 达到高用量端，总计约 **3,449,144 Credits/月**。若可用月度总容量确为 **2,310,000 Credits**，高用量端会超出约 **1,139,144 Credits**。因此，是否超额主要取决于 Cowork，不能仅通过调低 Lead 预测解决。

## 1. 当前数据与建模口径

按此前使用的近似口径，把五年看作 60 个月：

| 对象 | 较早 37 个月记录量 | 最近 23 个月记录量 | 较早期间月均 | 近期月均 |
|---|---:|---:|---:|---:|
| Lead | 1,713 − 1,379 = **334** | **1,379** | **9.03** | **59.96** |
| Opportunity | 4,551 − 1,724 = **2,827** | **1,724** | **76.41** | **74.96** |

Lead 的两个期间均值相差约 **6.64 倍**，即后期比早期高约 **564%**。这是两个期间均值的变化，**不是实际年增长率**。Opportunity 两段月均则基本持平。

以下模型暂定第 1 至 37 个月为较早期间，第 38 至 60 个月为最近期间，且两个数据集的统计截止日、创建日期口径和筛选条件一致。由于目前没有逐月记录，模型能提供情景估算，但不能确定实际月度曲线。

## 2. 三种增长模型及结果

### 模型 A：近期水平持平——低情景

假设最近 23 个月的平均水平延续到当前月，不再增加：

\[
当前月估算=\frac{最近23个月记录量}{23}
\]

- Lead：\(1,379 ÷ 23 = 59.96\)，约 **60 条/月**。
- Opportunity：\(1,724 ÷ 23 = 74.96\)，约 **75 条/月**。

这是较保守、也容易解释的规划下限。它不假设增长持续，也不代表业务一定会停滞。

### 模型 B：线性增长——中情景

**只有在每月新增记录数以相近的绝对数量增加时，才适合用一次函数描述。**当前汇总数据无法证明这一点，但可以用两段期间的平均时间点拟合一个线性情景。

设第 \(t\) 个月的记录量为 \(y_t=a+bt\)。较早 37 个月的中心约为 \(t=19\)，最近 23 个月的中心约为 \(t=49\)，两个中心相距 30 个月。

Lead 的月均每月绝对变化：

\[
b=\frac{59.96-9.03}{49-19}\approx1.70\text{ 条/月}
\]

因此：

\[
y_{60}\approx9.03+1.70(60-19)=78.63
\]

约为 **79 条 Lead/月**。这里的 **1.70 条/月**指每过一个月，月新增量约增加 1.70 条，不是增加 1.70%。

Opportunity 也按相同方法拟合，斜率约 **−0.048 条/月**，得到约 **74.43 条/月**，预算上仍约为 **74–75 条/月**。

> **回答“当前曲线能不能视为一次函数”：**可以把线性增长当作中情景，但不能断言实际业务就是线性增长。它描述的是**每月记录数的绝对变化**，与每月按固定百分比复合增长的指数模型不同。

### 模型 C：指数增长——高情景

假设记录量每月按固定比例 \(r\) 复合增长：

\[
y_t=a(1+r)^{t-1}
\]

用两个期间的累计量拟合 Lead 增长率：

\[
\frac{1,379}{334}
=
\frac{q^{37}+q^{38}+\cdots+q^{59}}{1+q+\cdots+q^{36}},
\qquad q=1+r
\]

求得：

- Lead 月增长率约 **7.06%**。
- 对应年化增长率：\((1+7.06\%)^{12}-1\approx\) **126.62%**。
- 反推第 1 个月约 **2.06 条**，推算第 60 个月约 **114.82 条**，即约 **115 条 Lead/月**。

Opportunity 用相同方法拟合，月增长率约 **−0.064%**，年化约 **−0.76%**，推算约 **74 条/月**。这与 Opportunity 两段月均接近持平的结论一致。

**指数模型适合作为高情景压力测试，不应作为 Lead 的唯一预测。**它假设高增长持续，现有两段汇总数据无法证明这一假设。

### 对数模型：结果与限制

用 \(y_t=a+b\ln(t)\)，并让模型分别符合两段期间的累计记录量，Lead 得到：

\[
y_t\approx-105.11+42.52\ln(t)
\]

第 60 个月约为 **69 条 Lead**。但这个方程在早期月份会算出负数，而 Lead 记录不可能为负。因此它虽然能符合两个期间的总量，**并不是适合用来设定业务下限的可靠模型**。

Opportunity 的对数拟合当前约 **75 条**，和近期均值接近。综合而言，用“近期水平持平”作为下限更清晰，也更容易向业务用户解释。

## 3. Lead 与 Opportunity 业务量模型汇总

| 对象 | 低：近期水平持平 | 中：线性模型 | 高：指数模型 | 判断 |
|---|---:|---:|---:|---|
| Lead | **60** | **79** | **115** | 不同增长假设会显著影响估算 |
| Opportunity | **75** | **74** | **74** | 各模型结果接近，按约 75 条/月规划 |

## 4. 对月度 Credits 用量和容量的影响

为了显示增长量对 Credits 预算的影响，以下暂时沿用之前三份 Agent 估算报告的其他输入：

- Qualification Agent：原配置对应 **242.25 Credits/Lead**。
- Opportunity Agent：沿用每 14 天自动刷新、每月 15 次手动刷新、20 名销售授权邮件、8 个自定义提示词及平均 2 个竞争对手。对应月度公式约为 **486 × Opportunity 数量 + 20,645 Credits**。
- Sales Research Agent：沿用原估算 **76,800 Credits/月**。
- Cowork：沿用 **1,752,960–3,296,480 Credits/月**。

| 情景 | Lead / Opportunity | Qualification | Opportunity Agent | Sales Research Agent | 三项 Sales Agent 合计 | 加 Cowork 后总量/月 | 占 2,310,000 总量 |
|---|---|---:|---:|---:|---:|---:|---:|
| 低：近期水平持平 | 60 / 75 | 14,535 | 57,095 | 76,800 | 148,430 | **1,901,390–3,444,910** | **82.31%–149.13%** |
| **中：线性模型** | **79 / 74** | 19,048 | 56,816 | 76,800 | 152,664 | **1,905,624–3,449,144** | **82.49%–149.31%** |
| 高：指数模型 | 115 / 74 | 27,814 | 56,819 | 76,800 | 161,433 | **1,914,393–3,457,913** | **82.87%–149.69%** |

数字有四舍五入，故表中展示的 Agent 用量相加可能有微小差异。

### 容量规划建议

1. **以中情景作为当前预算基准：约 79 条 Lead、75 条 Opportunity/月。**它比单纯使用近期均值更具增长余量，但没有把指数情景假设当成确定事实。
2. **用高情景做容量压力测试。**即便 Lead 按指数模型升至约 115 条，Sales Agent 用量相对 Cowork 总量仍较小；Cowork 高用量端是超额的主要驱动。
3. **建议给 Cowork 设月度上限，并依据首个完整月实际消耗调整。**若将 2,310,000 视为可供这些工作负载使用的容量，中情景下扣除三项 Sales Agent 后，Cowork 可用上限约为 **2,157,336 Credits/月**。若先只确认了 2,150,000 个采购包可用，则对应上限约为 **1,997,336 Credits/月**。
4. **首次授权邮件分析单独计入发生月份。**Opportunity Agent 报告中的 **6,000 Credits** 是 20 名销售首次授权后历史邮件分析的一次性估算；上表的 Opportunity Agent 月度用量沿用不包含这一项的常态估算。发生该一次性用量的月份，应额外计入 6,000 Credits。
5. **核实生产环境实际可用余额。**2,310,000 是基于 160 个 Premium 许可附带额度和 86 个容量包的名义总量。环境分配及其他工作负载可能减少可用余额；因此应在管理中心确认具体环境额度后再设定 Cowork 限额。

**更可靠的后续计算方法：**导出至少 24 个月、按月分组的 Lead 与 Opportunity 创建记录数，再计算真实同比、季节性和移动平均。到那时才能判断 Lead 是否线性增长、增长是否减速，或是否只是业务量在某个月发生阶跃式增加。


Ran terminal command: @'
const sets={Lead:[334,1379],Opportunity:[2827,1724]};function seq(alpha,r0=0){let a=[1];for(let i=0;i<59;i++){let r=r0+alpha*i;if(r<=-1)return null;a.push(a[i]*(1+r));}return a;}for(const [name,[S1,S2]] of Object.entries(sets)){let lo=name==='Lead'?0:-0.001,hi=name==='Lead'?.01:0;function ratio(a){let x=seq(a);if(!x)return -Infinity;let s1=x.slice(0,37).reduce((p,v)=>p+v,0),s2=x.slice(37).reduce((p,v)=>p+v,0);return s2/s1;}const target=S2/S1;for(let i=0;i<150;i++){let mid=(lo+hi)/2;if(ratio(mid)<target)lo=mid;else hi=mid;}let alpha=(lo+hi)/2,x=seq(alpha),base=S1/x.slice(0,37).reduce((p,v)=>p+v,0),current=base*x[59],s1=base*x.slice(0,37).reduce((p,v)=>p+v,0),s2=base*x.slice(37).reduce((p,v)=>p+v,0);console.log(name,{alpha,ppMonth:alpha*100,r0:0,currentRate:alpha*59,annualCurrent:(1+alpha*59)**12-1,base,current,s1,s2,month58:base*x[58],delta:current-base*x[58],rStart:0,rEnd:alpha*59,ratio});}
'@ | node -

Ran terminal command: @'
const sets={Lead:[334,1379],Opportunity:[2827,1724]};function vals(alpha,r0){let a=[1];for(let i=0;i<59;i++){let r=r0+alpha*i;if(r<=-1)return null;a.push(a[i]*(1+r));}return a;}for(const [name,[S1,S2]] of Object.entries(sets)){for(const start of [0,.01,.02]){let lo=-.002,hi=.015;function ratio(alpha){let x=vals(alpha,start);if(!x)return -Infinity;return x.slice(37).reduce((s,v)=>s+v,0)/x.slice(0,37).reduce((s,v)=>s+v,0)};const target=S2/S1;for(let i=0;i<160;i++){let mid=(lo+hi)/2;if(ratio(mid)<target)lo=mid;else hi=mid;}let alpha=(lo+hi)/2,x=vals(alpha,start),scale=S1/x.slice(0,37).reduce((s,v)=>s+v,0),current=scale*x[59],currentR=start+alpha*59;console.log(name,{start,alpha,currentR,current,annual:(1+currentR)**12-1,earlyBase:scale,rateBeforeLast:start+alpha*58});}}
'@ | node -

Ran terminal command: @'
let L=144.2588085603123,O=74.10270363874322;let sqa=L*242.25,opp=20645+486*O,sales=sqa+opp+76800;let low=sales+1752960,high=sales+3296480;console.log({sqa,opp,sales,low,high,pctLow231:low/2310000*100,pctHigh231:high/2310000*100,pctLow215:low/2150000*100,pctHigh215:high/2150000*100});
'@ | node -

## 加入“增长率也在变化”的加速模型

可以建立这种模型，但需要说明：**现有数据只有两个期间的累计量，无法同时独立算出起始月数量、初始增长率和增长加速度。**因此，模型必须增加一个公开的假设。

下面用一个简单、可复算的加速模型：**假设五年周期开始时，月增长率为 0%，之后每月按固定百分点增加或减少**。用两段累计记录量求解增长加速度和起始数量。

**按此模型，Lead 当前完整月估算约为 144 条，Opportunity 约为 74 条。**Lead 的结果高于此前固定比例增长模型的约 115 条，可作为高增长容量压力情景；Opportunity 的历史数据并不支持其加速增长。

## 1. 数据显示近期 Lead 明显增加，但 Opportunity 没有

仍按近似 **60 个月**口径，把数据拆为较早 37 个月和最近 23 个月：

| 对象 | 较早 37 个月 | 最近 23 个月 | 较早期间月均 | 近期月均 |
|---|---:|---:|---:|---:|
| Lead | 1,713 − 1,379 = **334** | **1,379** | **9.03** | **59.96** |
| Opportunity | 4,551 − 1,724 = **2,827** | **1,724** | **76.41** | **74.96** |

最近 23 个月贡献了 **80.5% 的 Lead**，但只贡献 **37.9% 的 Opportunity**。这支持“Lead 近期量明显增加”，但不能单独证明增长率逐月加快；Opportunity 的近期平均量则与早期接近。

## 2. 加速模型与计算过程

设第 \(t\) 个月到第 \(t+1\) 个月的增长率为：

\[
r_t=r_0+\alpha(t-1)
\]

其中：

- \(r_0\)：周期初始月增长率；
- \(\alpha\)：每过一个月，月增长率变化的幅度；
- 本次固定假设 \(r_0=0\%\)，之后用历史总量反推 \(\alpha\)。

月记录量按复合方式变化：

\[
N_{t+1}=N_t(1+r_t)
\]

例如，当 \(\alpha>0\) 时，月增长率逐步上升，形成“增长率加速”的曲线。

### Lead 计算

周期开始时数量 \(N_1\) 和加速度 \(\alpha\) 要满足两段实际累计量：

\[
334=\sum_{t=1}^{37}N_t
\]

\[
1,379=\sum_{t=38}^{60}N_t
\]

设初始增长率 \(r_0=0\%\)，数值求解得到：

- 初始月记录量 \(N_1\approx5.57\)；
- 每月月增长率增加 \(\alpha\approx0.001973\)，即**每月增加约 0.197 个百分点**；
- 这个模型拟合出的早期 37 个月合计为 334，最近 23 个月合计为 1,379；
- 第 60 个月估算为 **144.26 条，约 144 条 Lead/月**；
- 模型中第 59 至第 60 个月的增长率约为 **11.45%**；从第 60 个月推到第 61 个月的模型增长率约为 **11.64%**。

这是一个明显加速的压力模型，并不是经逐月数据验证的实际轨迹。

### Opportunity 计算

同样设初始月增长率 \(r_0=0\%\)，用 2,827 和 1,724 两段总量求解：

- 初始月记录量 \(N_1\approx76.73\)；
- 每月月增长率变化 \(\alpha\approx-0.00002037\)，即**每月下降约 0.002 个百分点**；
- 第 60 个月估算为 **74.10 条，约 74 条 Opportunity/月**。

模型结果显示 Opportunity 略微下降，而不是加速上升。这与两段月均 **76.41 条**和 **74.96 条**接近的情况相符。

## 3. 固定增长与加速增长的比较

| 模型 | Lead 当前月 | Opportunity 当前月 | 适用解释 |
|---|---:|---:|---|
| 固定月比例增长，按历史总量拟合 | 约 **115** | 约 **74** | 增长率不变；可作为历史拟合参考 |
| **月增长率逐月变化，加速模型** | **约 144** | **约 74** | Lead 增长率持续提高；适合作为 Lead 的压力测试 |
| 近期 23 个月平均 | 约 **60** | 约 **75** | 假设近期水平持平；作为简单运行量参考 |

## 4. 如何向客户呈现

建议将 **144 条 Lead/月**写成“加速增长压力情景”，不要写成已证实的实际月量或预测结果。可使用以下表述：

> **近期 Lead 记录高度集中：最近约 23 个月占近五年记录的 80.5%。为评估增长加速时的容量需求，采用“初始月增长率为 0%、此后每月增长率增加约 0.197 个百分点”的加速模型。该模型与现有两段累计记录量相符，估算当前完整月约为 144 条 Lead。由于缺少逐月明细，此结果用于压力测试，不代表已验证的实际增长曲线。Opportunity 历史数据未显示类似增长，估算约为 74 条/月。**

按你此前的 Agent 估算参数，Lead 使用加速模型、Opportunity 使用上述拟合结果时，三项 Sales Agent 合计约为 **168,406 Credits/月**。若再加上 Cowork 的 **1,752,960–3,296,480 Credits/月**估算，总量约为 **1,921,366–3,464,886 Credits/月**。如果可共同使用的总容量为 **2,310,000 Credits/月**，Cowork 的高用量情景仍会超过容量。因此，应把加速模型与 Cowork 上限一起用于容量压力测试。

**重要限制：**\(r_0=0\%\) 是为了让现有两个累计数据组可以求解加速度而增加的假设，不是历史数据直接观测到的事实。要确认 Lead 增长是否真的在加速，需要提取逐月记录数，并比较相邻月份增长率是否持续上升；最后一个统计月份若不完整，也应按实际天数修正。