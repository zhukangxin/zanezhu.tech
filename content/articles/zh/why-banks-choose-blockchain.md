---
title: "银行明知稳定币是中心化清算，为何仍高举区块链大旗？"
date: 2026-12-04
description: "拆开来看，稳定币跨境支付是一套中心化的清算体系，银行业的人对此心知肚明，却依然拥抱区块链，并以它的名义宣传支付创新。原因不在技术，而在银行怎么做决定、怎么参与竞争。银行的理由都站得住，但没有一条需要区块链在技术上更胜一筹。"
tags: ["稳定币", "区块链", "银行", "代币化", "跨境支付"]
publication: ""
external_url: ""
cover: "/images/uploads/cover_zh_why-banks-choose-blockchain.png"
draft: false
---

> 相关文章：[稳定币的经济学：发行方为什么像一家私有跨境清算所](/zh/articles/stablecoin-private-clearing-house/) · [区块链：信任的锚点，而不是业务的容器](/zh/articles/blockchain-trust-anchor/)
>
> 数据截至 2026 年 12 月。本文不构成投资建议，也不是法律意见。

## 一、一个看似矛盾的现象

这两年，大银行谈支付创新，几乎言必称区块链。摩根大通把区块链部门改名为 Kinexys，还在公链上发行了存款代币；花旗把基于区块链的 Token Services 一路铺到了七个市场。

可如果把一笔稳定币跨境支付拆开来看，它其实并不神秘。用户把钱交给发行方，钱进了发行方的池子；发行方用一本账记下谁拥有多少；付款双方用同一种代币计价；最后，跨国的清算在发行方自己的账上完成。说到底，这是一套中心化的清算体系，只是披了一件去中心化的外衣。

银行业的人比谁都清楚这一点。那么，他们为什么还要用区块链，还要以区块链的名义大张旗鼓地宣传？

我的看法是，这是一笔商业账和治理账，而不是一个技术判断。银行选择区块链的理由有很多，而且大多站得住，但没有一个理由需要“区块链技术更好”作为前提。所以，银行用了区块链，并不能说明区块链更先进。

下面我先把稳定币支付的实质讲清楚，再从银行内部怎么做决定、外部怎么参与竞争两个角度来看，接着问一个客户最关心的问题：这样真的更方便吗？最后回头看看那些没做成的项目说明了什么。

## 二、稳定币支付到底是什么

用户把美元交给发行方，换回等额的代币。钱进了发行方的池子，利息也归了发行方。Circle 2024 年约 16.8 亿美元的收入，几乎全部来自储备利息（[S&P Global](https://www.spglobal.com/market-intelligence/en/news-insights/research/circle-internet-s-revenue-set-to-surge-as-stablecoin-adoption-ac)；[Coin Metrics](https://coinmetrics.substack.com/p/state-of-the-network-issue-307) 估算为 99%）。美国的 GENIUS 法案又明确不允许发行方给持币人付息（[Latham & Watkins](https://www.lw.com/en/insights/2025/07/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us)），所以持币人实际上放弃了把钱存在银行本可以拿到的那份利息。

链上的记录只是信息。它和真金白银能不能对得上，取决于发行方，也取决于发行方把钱存在哪家银行。2023 年 3 月硅谷银行倒闭，Circle 承认约 400 亿美元储备中有 33 亿美元存在那里，USDC 随即跌到 0.88 美元左右（[The Block](https://www.theblock.co/post/218993/usdc-and-dai-remain-at-about-0-90-following-circles-disclosure-of-funds-at-svb)），直到监管宣布储户全额兑付，价格才恢复（[Circle 公告](https://www.circle.com/fr/pressroom/3-3-billion-of-usdc-reserve-risk-removed-dollar-de-peg-closes)）。区块链并没有消除信任风险，只是把风险挪到了、也集中到了发行方和运营方身上，这一点我在[《区块链：信任的锚点，而不是业务的容器》](/zh/articles/blockchain-trust-anchor/)中专门讨论过。

国际清算银行（BIS）的判断也差不多。它在 2025 年年报中认为，稳定币在单一性、弹性和完整性三项检验上表现都不好，撑不起整个货币体系（[BIS 2025 年年报第三章](https://www.bis.org/publ/arpdf/ar2025e3.htm)）；2026 年年报又补充说，稳定币所依托的公链还面临扩展性的难题（[BIS 2026 年年报第三章](https://www.bis.org/publications/aer-2026/anchoring-trust-money)）。

值得注意的是，BIS 自己描绘未来货币体系时，用的核心词是“统一账本”，也就是把代币化的央行货币、银行存款和其他资产放到同一个平台上（[BIS 2023 年年报第三章](https://www.bis.org/publ/arpdf/ar2023e3.htm)）。效率从哪里来，监管者看得很清楚：来自账本统一、计价单位统一，而不是来自去中心化。

## 三、银行内部：怕出错，重业务

银行天生厌恶风险，看重的是业务能不能稳妥、快速地跑起来，而不是技术是否最先进。用传统的分布式数据库做一套跨机构、跨国的统一账本，技术上也许更好，但银行从来没有独立做过这样的系统。共识怎么达成、权限怎么分配、账怎么对、多家机构怎么一起运维，全都要从头设计，周期长，变数也大。

现成的开源方案就省事得多。以太坊主网从 2015 年 7 月上线以来一直在运行（[ethereum.org](https://ethereum.org/en/ethereum-history-founder-and-ownership/)），这样的运行记录拿给风控部门和监管看，比一套从没跑过的自研系统有说服力得多。当然，银行用的大多是改造过的许可链，真正继承下来的是成熟的代码和业内的认可，并不是公链的全部运行记录。

就连技术投入最多的摩根大通也是这么做的。它在 2016 年基于以太坊的开源代码做了许可链 Quorum，到 2020 年干脆把 Quorum 交给 ConsenSys 维护，自己转为客户（[American Banker](https://www.americanbanker.com/news/consensys-acquires-jpmorgans-quorum-blockchain-technology)）。摩根大通、星展和渣打合资的 Partior，2021 年成立时也计划建在 ConsenSys Quorum 之上（[Forkast](https://forkast.news/?p=23522)）。

自研大系统的风险并不是假设。澳大利亚证券交易所用 Digital Asset 的技术重建 CHESS 清算系统，折腾了好几年，2022 年宣布放弃，核销了 2.45 亿到 2.55 亿澳元（[The Block](https://www.theblock.co/post/187809/asx-cancels-years-long-blockchain-settlement-and-clearing-system-project)）。独立评审认为，这个项目在技术、治理和交付上都有重大问题（[iTnews](https://www.itnews.com.au/news/asx-axes-blockchain-based-core-replacement-587904)）。对银行来说，一笔可以预期的成本，远比一笔可能更低、却说不准的成本让人放心。

还有一层是人的因素。经济学里有一项经典研究发现，在意名声的管理者往往会跟着同行做投资决定，哪怕自己掌握的信息并不支持这样做；这对整个社会未必有利，对个人却很理性（[Scharfstein & Stein, 1990](https://econpapers.repec.org/RePEc:aea:aecrev:v:80:y:1990:i:3:p:465-79)）。跟着行业走，即使失败了也说得过去；自己另起炉灶失败了，责任只能自己扛。

客户那一头，其实也不在乎底层用的是什么。G20 跨境支付路线图要解决的是四件事：太贵、太慢、门槛太高、不够透明（[FSB](https://www.fsb.org/work-of-the-fsb/payments-and-market-infrastructures/cross-border-payments/)），没有一件是“用什么技术”。花旗做 Token Services，起因也是财资客户想要 7×24 小时的现金管理和贸易服务（[American Banker](https://www.americanbanker.com/news/citi-token-services-makes-real-time-borderless-payments-possible)）。

既然客户只看业务，那谁先把业务做起来，谁就占住了市场；占住了市场，标准怎么定、技术怎么选，也就由谁说了算。摩根大通称它的区块链平台累计处理过超过 1.5 万亿美元的交易，日均超过 20 亿美元（[J.P. Morgan](https://www.jpmorgan.com/insights/payments/payment-trends/introducing-kinexys)）。反过来，几家银行合办的贸易融资平台 we.trade 关门时坦承，业务增长不够快，没能形成撑起公司的网络效应（[S&P Global](https://www.spglobal.com/marketintelligence/en/news-insights/latest-news-headlines/trade-finance-industry-remains-hopeful-on-blockchain-despite-failed-projects-72557910)）。决定成败的是网络有多大，而不是用了什么技术。电信业走过同样的路，标准往往由最早铺开业务、连接最多对手方的一方定下来，我在[《从程控交换到稳定币》](/zh/articles/telecom-lessons-for-stablecoin-competition/)里讲过这段历史。

## 四、银行外部：为什么要高调宣传

首先是守住存款。稳定币发行方在做的，是一本绕开银行的统一账本。钱一旦沉淀到稳定币里，银行丢掉的就是存款、流水和客户。摩根大通在 Base 链上推出的存款代币 JPMD，明确定位为给机构客户提供“稳定币之外的选择”，而且可以向持有人付息（[J.P. Morgan](https://www.jpmorgan.com/payments/newsroom/kinexys-usd-digital-deposit-tokens)），2025 年 11 月已经正式开放（[The Block](https://www.theblock.co/post/378493/jpmorgan-deposit-token-jpm-coin)）。能付息，正是银行压过稳定币的地方，因为稳定币被法律禁止付息。花旗也把基于许可链的 Token Services 和 7×24 美元清算接到了一起（[花旗，2025](https://www.citigroup.com/global/news/press-release/2025/citi-integrates-citi-token-services-with-24-7-usd-clearing-real-time-cross-border-payments-liquidity-management)），到 2026 年 9 月已覆盖七个市场（[花旗，2026](https://www.citigroup.com/global/news/press-release/2026/citi-token-services-expands-global-footprint-japan-united-arab-emirates)）。

其次是解决“谁当中心”的难题。几家银行、几个国家共用一本账，难的从来不是技术，而是由谁来管。没有银行愿意让竞争对手掌握共同的账本，也没有国家愿意把跨境清算交给别国的央行。区块链“名义上的去中心化”，正好给了各方一个都能接受的说法。BIS 牵头的 Agorá 项目有七家央行和四十多家金融机构参加，原型采用分层设计，让每家央行在共享平台上依然管着自己的货币和运营（[BIS](https://www.bis.org/media-releases/20260527-project-agora-shows-how-tokenisation-can-improve-wholesale-cross-border-payments-work-will)）。mBridge 则是反面的例子。BIS 在 2024 年 10 月退出，把项目移交给参与的央行（[BIS](https://www.bis.org/project/mbridge)），当时外界担心它会被用来绕开制裁（[Bloomberg Law](https://news.bloomberglaw.com/banking-law/bis-steps-back-from-digital-payment-project-touted-by-putin-1)）；2026 年 9 月，沙特也以治理和合规为由退出（[Business Today](https://www.businesstoday.in/world/story/saudi-arabia-exits-china-backed-mbridge-platform-amid-governance-and-compliance-concerns-556677-2026-09-20)）。账本由谁控制，才是跨国清算的核心问题，[《什么时候真的需要区块链？》](/zh/articles/blockchain-boundaries-mbridge/)一文对此有更多讨论。

还有一个很现实的原因：资产和客户已经在链上了。以太坊主网上的代币化现实资产已超过 170 亿美元，约占全部链上现实资产的三分之一，上面的稳定币也超过 1750 亿美元（[The Block](https://www.theblock.co/news/ecosystems/2026-02-17-ethereum-tokenized-rwa-market-jump-390130)）。摩根大通同样把代币化货币基金 MONY 放到了以太坊上（[CryptoSlate](https://cryptoslate.com/tokenized-treasuries-skyrocketed-125-creating-a-specific-programmable-cash-loop-that-traditional-banks-are-now-scrambling-to-copy/)）。资产和客户在哪里，银行的接口就得修到哪里。

## 五、监管、名声、收入，以及一份便宜的期权

监管也在推着银行往链上走。GENIUS 法案于 2025 年 7 月 18 日签署，最晚 2027 年 1 月 18 日生效（[Baker McKenzie](https://insightplus.bakermckenzie.com/bm/banking-finance_1/united-states-the-genius-act-a-new-federal-framework-for-stablecoin-issuers-custodians-and-banks)）。受保存款机构的子公司可以申请成为合规发行方，储备管理和托管也有了明确的规则（[Gibson Dunn](https://www.gibsondunn.com/the-genius-act-a-new-era-of-stablecoin-regulation/)）。路已经修好，银行顺着走，拿牌照、占位置都会容易得多。

“区块链”这几个字本身也值钱。2017 年，一家叫 Long Island Iced Tea 的饮料公司只是改名为 Long Blockchain，股价盘中就涨了 289%（[Bloomberg](https://www.bloomberg.com/news/articles/2017-12-21/crypto-craze-sees-long-island-iced-tea-rename-as-long-blockchain)）。银行同样在意品牌，摩根大通把 Onyx 改名为 Kinexys 时，就宣称要加快把区块链和代币化带进主流金融（[Finextra](https://finextra.com/newsarticle/45018/jp-morgan-rebrands-onyx-to-kinexys-for-blockchain-charge)）。

钱的方面更实在。Circle 2024 年付给 Coinbase、Binance 等分销伙伴大约 10.1 亿美元（[Coin Metrics](https://coinmetrics.substack.com/p/state-of-the-network-issue-307)）。持币人放弃的那部分利息，最后在发行方和渠道之间分掉了。银行无论是自己发行、替别人托管储备，还是做分销，都能分到一杯羹。

最后，这些投入对银行来说更像一份便宜的期权。它们往往拉上伙伴一起出钱：Partior 由摩根大通、星展和淡马锡发起，渣打随后加入，后来又融了 6000 万美元的 B 轮（[Yahoo Finance](https://sg.finance.yahoo.com/news/partior-blockchain-payment-network-backed-093028201.html)）；摩根大通把 Quorum 交出去的同时，还投资了 ConsenSys（[Sullivan & Cromwell](https://www.sullcrom.com/About/News-and-Events/Highlights/2020/September/SC-Advises-ConsenSys-in-Acquiring-Quorum-Enterprise-Blockchain-Platform-from-JPMorgan)）。花的钱有限，又给未来留了位置，这就是期权的样子。

## 六、对客户来说，真的更方便吗？

银行推稳定币方案，最常说的理由是让客户付款更方便。这一点其实值得打个问号。

首先，愿意直接拿稳定币付款的客户毕竟是少数。麦肯锡和 Artemis 把链上交易逐笔剔除交易所划转、套利和自动化合约之后发现，2025 年真正用于支付的稳定币大约只有 3900 亿美元，约占全球支付总额的 0.02%（[McKinsey](https://www.mckinsey.com/industries/financial-services/our-insights/stablecoins-in-payments-what-the-raw-transaction-numbers-miss)；[American Banker](https://www.americanbanker.com/payments/news/stablecoins-draw-attention-but-are-still-a-tiny-market)）。

对大多数客户来说，用稳定币付一笔跨境款，要先把付款方的货币换成稳定币，到了对方那里，再把稳定币换成收款方的货币，等于做了两次类似外汇兑换的操作。哈佛商学院的研究者在 BIS 年会上把这种模式称为“稳定币三明治”：两头各经过一次出入金，链上转账本身几乎不花钱，但交易所手续费和出入金的固定费用一样都少不了（[BIS 年会论文，2026](https://www.bis.org/events/20260626/25th-bis-annual-conference/25th-annual-conference-du.pdf)）。The Block 的说法更直接：稳定币几秒钟就能跨境，但成本大多转移到了出入金、汇率差价和合规检查上（[The Block](https://www.theblock.co/learn/410227/stablecoins-and-cross-border-payments)）。

门槛也更高了。客户不但要有银行账户，付款和收款双方还都得在同一条区块链上开好钱包。不同的链、不同的稳定币之间并不天然相通，BIS 2026 年年报也把互操作性受限列为现有稳定币安排的短板之一（[BIS 2026 年年报第三章](https://www.bis.org/publ/arpdf/ar2026e3.htm)）。

至于持有稳定币的这段时间要不要牺牲利息，并没有统一的答案，要看监管规则和银行自己怎么设计。按 GENIUS 法案，稳定币发行方不能付息（[Latham & Watkins](https://www.lw.com/en/insights/2025/07/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us)）；摩根大通的存款代币 JPMD 本质上是银行存款，就可以付息（[J.P. Morgan](https://www.jpmorgan.com/payments/newsroom/kinexys-usd-digital-deposit-tokens)）。同样叫“链上美元”，客户损失的利息可能完全不同。

更根本的是，站在客户的角度，用稳定币在区块链上付款，和同一家银行集团在不同国家开户的两个客户之间做一笔同币种的跨境转账，几乎没有什么两样。花旗 Token Services 做的，正是让客户在参与的花旗各国分行之间 7×24 小时划转资金，用的还是客户现有的银行账户（[花旗](https://www.citigroup.com/global/businesses/services/services-digital-assets)）。钱始终在一家机构的账上，只是从一个户头记到另一个户头。我在[《稳定币的经济学》](/zh/articles/stablecoin-private-clearing-house/)里也讲过，链上转账在经济上就相当于同一家银行内部两个账户之间的转账。银行集团内部早就能做到的事，换上区块链的名字，并没有给客户带来多少新的便利。

再往前推一步。如果同一银行集团内两个客户之间的同币种付款，也能做到合规检查自动化、系统 7×24 小时运行，那么用传统系统付款和用区块链付款，其实已经没有多大区别了。而这两件事，传统系统正在做到。美联储的 FedNow 从 2023 年 7 月上线起，就是全年无休、全天候运行（[美联储](https://www.federalreserve.gov/paymentsystems/FedNow_about.htm)）；花旗的 24/7 美元清算是传统系统，已经有 250 多家银行在用（[花旗](https://www.citigroup.com/rcs/citigpa/storage/public/unlocking-value-for-banks-in-a-real-time-world-leveraging-instant-payments-article.pdf)）。跨行的环节也并不慢：经 Swift 发出的跨境付款，90% 在一小时内就到了收款银行，剩下的时间多半耗在收款端，其中一部分来自银行后台的批处理（[Swift](https://www.swift.com/news-events/news/swift-data-shows-focus-needed-beneficiary-leg-faster-international-payments)）；Swift 也在推付款预校验这类服务，把检查提前、做成自动化（[Swift](https://www.swift.com/news-events/press-releases/swifts-cross-border-payments-processing-speed-surpasses-g20-target)）。卡住速度的，是合规和后台流程，而不是账本用了什么技术。把合规自动化、让系统全天候运转，这些改进放在传统系统上同样管用。

话说回来，这套方案对银行并不是没有用处。它给了银行一个重新给跨境支付定价的理由。传统跨境汇款一直不便宜：G20 路线图推行五年后，FSB 承认汇款的全球平均成本仍然降不下来（[FSB，2025](https://www.fsb.org/2025/10/g20-roadmap-for-cross-border-payments-consolidated-progress-report-for-2025/)）。前面提到的哈佛研究也指出，大型跨国银行自己拿到的批发外汇成本只有 5 到 10 个基点，而在它们抽样的个人跨境电汇里，汇率成本大约在 200 到 470 个基点之间，另外还要收 25 到 45 美元的电汇手续费（[BIS 年会论文，2026](https://www.bis.org/events/20260626/25th-bis-annual-conference/25th-annual-conference-du.pdf)）。银行如果直接全面降价，等于主动让出一整块收入；另开一条“稳定币通道”，就可以只给愿意多走几步的客户一个不同的价格。

这样一来，客户也多了一种选择。愿意开钱包、多换一次汇、忍受一些麻烦的，可以换来全天候到账，或者更低的费用；不想折腾的，继续走原来的通道。花旗介绍 Token Services 时，强调的正是全天候的跨境到账，以及客户不必再提前预留资金（[花旗，2025](https://www.citigroup.com/global/news/press-release/2025/citi-integrates-citi-token-services-with-24-7-usd-clearing-real-time-cross-border-payments-liquidity-management)）。从这个角度看，稳定币方案与其说是支付创新，不如说是银行给跨境支付做的一次产品分层和差别定价。对银行，这是一门好生意；对客户，这是多出来的一个选项。但它改变的是价格和包装，而不是支付本身的效率。

## 七、那些没做成的项目

宣传和实效之间，常常有不小的落差。三十多家银行参与、基于 R3 Corda 的贸易融资网络 Marco Polo，2023 年 2 月进入破产程序（[GTR](https://www.gtreview.com/news/top-stories/marco-polo-brings-in-liquidators-as-funds-run-dry/)），它的产品负责人说，问题本质上出在商业模式（[S&P Global](https://www.spglobal.com/marketintelligence/en/news-insights/latest-news-headlines/trade-finance-industry-remains-hopeful-on-blockchain-despite-failed-projects-72557910)）。十二家银行持股、基于 Hyperledger Fabric 的 we.trade，2022 年因为融不到钱而关门（[GTR](https://www.gtreview.com/news/top-stories/we-trade-calls-it-quits-after-running-out-of-cash/)）。前面提到的澳交所项目也在同一年放弃。金融科技公司 MonetaGo 则因为扩展性问题，干脆把生产系统从区块链搬到了云上（[GTR](https://www.gtreview.com/news/digital-trade/exclusive-monetago-ditches-blockchain-amid-scalability-concerns/)）。这些项目缺的不是区块链，而是足够多的用户和走得通的商业模式。

再看那些还在运行的银行项目，用的都是许可链，而且离不开数据库。花旗 Token Services 用的是私有许可账本，再配上一套承载业务逻辑的分布式数据库（[American Banker](https://www.americanbanker.com/news/citi-token-services-makes-real-time-borderless-payments-possible)）；摩根大通的 JPMD 虽然放在公链上，也只对自己的机构客户开放（[Banking Dive](https://www.bankingdive.com/news/jpmorgan-chase-to-launch-deposit-token/751083/)）。说法也在悄悄改变，BIS 现在讲的是“代币化的统一账本”（[BIS 2025 年年报第三章](https://www.bis.org/publ/arpdf/ar2025e3.htm)），“区块链”这个词提得越来越少。大家心里其实都明白，价值在于统一的账本和统一的规则，而不在“链”本身。

## 八、结语

回过头看，银行拥抱区块链的理由都站得住。对内，是怕出错、重业务、随大流；对外，是守住存款，找一个各方都能接受的中立外壳，接入链上已有的资产和客户，顺着监管走，借一借名声，分一份收入，再顺势给跨境支付重新定个价。可这些理由没有一个需要区块链在技术上更胜一筹。所以，银行用了区块链，并不能证明区块链更先进；对客户来说，它带来的便利也未必比银行集团内部的跨境转账更多。信任风险也没有消失，只是集中到了运营者手里，而银行这么积极，正是想成为那个被集中信任的运营者。

那么，银行到底该怎么做？如果银行真的希望给客户提供良好的体验，同时节约自身的投资，那么实质性、可持续的战略举措，是优化现有的行内支付系统和运营生态：让合规检查、换汇和支付都能自动完成，并且 7×24 小时运行。这条路已经有人在走。花旗不依赖区块链的 24/7 美元清算，已经有 250 多家银行在用（[花旗](https://www.citigroup.com/rcs/citigpa/storage/public/unlocking-value-for-banks-in-a-real-time-world-leveraging-instant-payments-article.pdf)）；Swift 的数据也说明，跨境付款慢，主要慢在收款端的后台处理（[Swift](https://www.swift.com/news-events/news/swift-data-shows-focus-needed-beneficiary-leg-faster-international-payments)）。FSB 在 2026 年 11 月的报告中同样强调，要让跨境支付更便宜、更快、更透明，私营部门要承担关键角色，其中就包括把现有系统现代化（[FSB，2026](https://www.fsb.org/2026/11/further-work-by-jurisdictional-authorities-and-private-sector-necessary-to-enhance-cross-border-payments/)）。比起推倒重来、另建一套链上体系，把已有的系统和流程打磨好，投入更可控，见效也更快；澳交所核销的约 2.5 亿澳元，就是另起炉灶可能付出的代价。

对想做更好支付基础设施的人来说，启示很直接：比的不是谁的技术更先进，而是谁能更早把足够多的参与方拉进同一套业务流程和标准。we.trade 和 Marco Polo 已经说明，没有网络规模，再好的技术也撑不起一个平台；反过来，一旦链上方案成了事实标准，更好的技术也可能被挡在门外很多年。这是挑战，也是机会。

你所在的机构做区块链项目，真正的理由是哪一条？

**延伸阅读：** [跨境支付不一定需要共享账本](/zh/articles/cross-border-payments-dont-need-blockchain/)、[从程控交换到稳定币](/zh/articles/telecom-lessons-for-stablecoin-competition/)、[稳定币的经济学：发行方为什么像一家私有跨境清算所](/zh/articles/stablecoin-private-clearing-house/)

## 参考资料

**国际组织与监管**

1. [BIS 2023 年年报第三章：未来货币体系蓝图](https://www.bis.org/publ/arpdf/ar2023e3.htm)
2. [BIS 2025 年年报第三章：下一代货币与金融体系](https://www.bis.org/publ/arpdf/ar2025e3.htm)
3. [BIS 2026 年年报第三章：锚定货币信任](https://www.bis.org/publications/aer-2026/anchoring-trust-money)
4. [BIS 新闻稿：Project Agorá 原型成果（2026-05-27）](https://www.bis.org/media-releases/20260527-project-agora-shows-how-tokenisation-can-improve-wholesale-cross-border-payments-work-will)
5. [BIS：Project mBridge](https://www.bis.org/project/mbridge)
6. [FSB：跨境支付](https://www.fsb.org/work-of-the-fsb/payments-and-market-infrastructures/cross-border-payments/)
7. [Latham & Watkins：GENIUS 法案解读](https://www.lw.com/en/insights/2025/07/the-genius-act-of-2025-stablecoin-legislation-adopted-in-the-us)
8. [Baker McKenzie：GENIUS 法案解读](https://insightplus.bakermckenzie.com/bm/banking-finance_1/united-states-the-genius-act-a-new-federal-framework-for-stablecoin-issuers-custodians-and-banks)
9. [Gibson Dunn：GENIUS 法案解读](https://www.gibsondunn.com/the-genius-act-a-new-era-of-stablecoin-regulation/)

**银行项目**

10. [J.P. Morgan：Introducing Kinexys](https://www.jpmorgan.com/insights/payments/payment-trends/introducing-kinexys)
11. [Finextra：Onyx 更名 Kinexys](https://finextra.com/newsarticle/45018/jp-morgan-rebrands-onyx-to-kinexys-for-blockchain-charge)
12. [J.P. Morgan：JPMD 存款代币](https://www.jpmorgan.com/payments/newsroom/kinexys-usd-digital-deposit-tokens)
13. [The Block：JPMD 在 Base 上线（2025-11）](https://www.theblock.co/post/378493/jpmorgan-deposit-token-jpm-coin)
14. [Banking Dive：JPMD 许可代币](https://www.bankingdive.com/news/jpmorgan-chase-to-launch-deposit-token/751083/)
15. [花旗新闻稿：Token Services 接入 7×24 美元清算（2025-09-29）](https://www.citigroup.com/global/news/press-release/2025/citi-integrates-citi-token-services-with-24-7-usd-clearing-real-time-cross-border-payments-liquidity-management)
16. [花旗新闻稿：Token Services 扩展至日本和阿联酋（2026-09-28）](https://www.citigroup.com/global/news/press-release/2026/citi-token-services-expands-global-footprint-japan-united-arab-emirates)
17. [American Banker：Citi Token Services](https://www.americanbanker.com/news/citi-token-services-makes-real-time-borderless-payments-possible)
18. [American Banker：ConsenSys 收购 Quorum](https://www.americanbanker.com/news/consensys-acquires-jpmorgans-quorum-blockchain-technology)
19. [Sullivan & Cromwell：Quorum 交易](https://www.sullcrom.com/About/News-and-Events/Highlights/2020/September/SC-Advises-ConsenSys-in-Acquiring-Quorum-Enterprise-Blockchain-Platform-from-JPMorgan)
20. [Forkast：Partior 基于 ConsenSys Quorum](https://forkast.news/?p=23522)
21. [Yahoo Finance：Partior B 轮融资](https://sg.finance.yahoo.com/news/partior-blockchain-payment-network-backed-093028201.html)
22. [Bloomberg Law：BIS 退出 mBridge](https://news.bloomberglaw.com/banking-law/bis-steps-back-from-digital-payment-project-touted-by-putin-1)
23. [Business Today：沙特退出 mBridge（2026-09）](https://www.businesstoday.in/world/story/saudi-arabia-exits-china-backed-mbridge-platform-amid-governance-and-compliance-concerns-556677-2026-09-20)

**市场与盈利**

24. [S&P Global：Circle 收入结构](https://www.spglobal.com/market-intelligence/en/news-insights/research/circle-internet-s-revenue-set-to-surge-as-stablecoin-adoption-ac)
25. [Coin Metrics：解读 Circle 上市文件](https://coinmetrics.substack.com/p/state-of-the-network-issue-307)
26. [The Block：USDC 因硅谷银行脱锚](https://www.theblock.co/post/218993/usdc-and-dai-remain-at-about-0-90-following-circles-disclosure-of-funds-at-svb)
27. [Circle：33 亿美元储备风险解除](https://www.circle.com/fr/pressroom/3-3-billion-of-usdc-reserve-risk-removed-dollar-de-peg-closes)
28. [The Block：以太坊代币化资产超 170 亿美元](https://www.theblock.co/news/ecosystems/2026-02-17-ethereum-tokenized-rwa-market-jump-390130)
29. [CryptoSlate：代币化国债与 MONY](https://cryptoslate.com/tokenized-treasuries-skyrocketed-125-creating-a-specific-programmable-cash-loop-that-traditional-banks-are-now-scrambling-to-copy/)
30. [Bloomberg：Long Blockchain 改名后股价飙升](https://www.bloomberg.com/news/articles/2017-12-21/crypto-craze-sees-long-island-iced-tea-rename-as-long-blockchain)

**失败案例**

31. [The Block：ASX 取消区块链清算项目](https://www.theblock.co/post/187809/asx-cancels-years-long-blockchain-settlement-and-clearing-system-project)
32. [iTnews：ASX 放弃区块链核心系统](https://www.itnews.com.au/news/asx-axes-blockchain-based-core-replacement-587904)
33. [GTR：we.trade 关闭](https://www.gtreview.com/news/top-stories/we-trade-calls-it-quits-after-running-out-of-cash/)
34. [GTR：Marco Polo 破产](https://www.gtreview.com/news/top-stories/marco-polo-brings-in-liquidators-as-funds-run-dry/)
35. [S&P Global：贸易融资区块链项目失败分析](https://www.spglobal.com/marketintelligence/en/news-insights/latest-news-headlines/trade-finance-industry-remains-hopeful-on-blockchain-despite-failed-projects-72557910)
36. [GTR：MonetaGo 放弃区块链](https://www.gtreview.com/news/digital-trade/exclusive-monetago-ditches-blockchain-amid-scalability-concerns/)

**学术与技术**

37. [Scharfstein & Stein (1990), Herd Behavior and Investment, American Economic Review](https://econpapers.repec.org/RePEc:aea:aecrev:v:80:y:1990:i:3:p:465-79)
38. [ethereum.org：以太坊历史](https://ethereum.org/en/ethereum-history-founder-and-ownership/)

**客户与成本**

39. [McKinsey：稳定币支付的真实规模](https://www.mckinsey.com/industries/financial-services/our-insights/stablecoins-in-payments-what-the-raw-transaction-numbers-miss)
40. [American Banker：稳定币仍是很小的市场](https://www.americanbanker.com/payments/news/stablecoins-draw-attention-but-are-still-a-tiny-market)
41. [Du, Scharfstein & Huang：Cross-Border Payments（第 25 届 BIS 年会，2026-06-26）](https://www.bis.org/events/20260626/25th-bis-annual-conference/25th-annual-conference-du.pdf)
42. [The Block：稳定币与跨境支付](https://www.theblock.co/learn/410227/stablecoins-and-cross-border-payments)
43. [花旗：Citi Token Services 产品页](https://www.citigroup.com/global/businesses/services/services-digital-assets)
44. [FSB：G20 跨境支付路线图 2025 年综合进展报告](https://www.fsb.org/2025/10/g20-roadmap-for-cross-border-payments-consolidated-progress-report-for-2025/)
45. [美联储：FedNow 服务介绍](https://www.federalreserve.gov/paymentsystems/FedNow_about.htm)
46. [花旗：Unlocking Value for Banks in a 24/7 Real-Time World](https://www.citigroup.com/rcs/citigpa/storage/public/unlocking-value-for-banks-in-a-real-time-world-leveraging-instant-payments-article.pdf)
47. [Swift：跨境支付提速应聚焦收款端](https://www.swift.com/news-events/news/swift-data-shows-focus-needed-beneficiary-leg-faster-international-payments)
48. [Swift：跨境支付处理速度超过 G20 目标](https://www.swift.com/news-events/press-releases/swifts-cross-border-payments-processing-speed-surpasses-g20-target)
49. [FSB：跨境支付改进需要各地监管和私营部门继续推进（2026-11-16）](https://www.fsb.org/2026/11/further-work-by-jurisdictional-authorities-and-private-sector-necessary-to-enhance-cross-border-payments/)
