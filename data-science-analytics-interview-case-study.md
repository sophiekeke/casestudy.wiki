## https://www.1point3acres.com/bbs/thread-330947-1-1.html

# 如何准备 Data Science/Analytics 面试

之前发的 `how to crack the data challenge` 得到大家好评，很多战友们发来站内信询问如何准备面试。于是再接再厉，把自己的经验总结出来，造福更多的战友们！

先说一下自己的情况。我自己是转专业的，没有相关的学位，国内学校普通，国外更是三流大学读的研究生，年纪还比较大，资质普通的不能再普通的普通人。但是我比较善于总结，比较有耐心（其实就是挂的太多了）。说这些就是希望鼓励那些转专业没有啥信心的同学们，我这么不利的情况下都可以做到，相信只要你不放弃，有策略地去准备，最后一定能有个好结果的。

广告：这次我主要想总结一下如何准备 data science/analytics 面试，重点会放在大家都头疼的 case interview 上面。其实思路跟我写的那篇如何准备 data challenge 差不多。首先你要先明确目标，data science 有很多 track：analytics, inference, machine learning。很多同学在面试初期犯的错误就是：只要是个 ds 职位就去面，但是并没有考虑到自身的情况。你适合什么职位？有多少时间准备？每个人精力有限，这里的每个方向准备的东西都不太一样，都准备得很细，真心没那么多时间。

那么大家会说了：我没啥工作经验，也不知道自己适合什么职位。这个时候可以在面试初期多试试不同的职位。如果你面了三家类似的职位，感觉问题很难，一面就挂了，说明你自己准备不够或者这个职位不适合你。我在面试初期也犯了这种错误，面了很多 ml 职位，还有混到 onsite 的，结果都是被一通虐。我自己还是准备了一些 ml 的东西，发现很多基础的东西都不懂，问得深入了就不行了。后来主攻 analytics 方向，基本所有的都能到 onsite 阶段了，这个时候就离拿到 offer 不远了。

我想说的就是找准一个方向准备，往最深最细的方向去准备。这里给大家科普一下 data science 的整个 lifecycle。Airbnb 的这篇文章介绍得很好：[At Airbnb, Data Science Belongs Everywhere](https://medium.com/airbnb-engineering/at-airbnb-data-science-belongs-everywhere-917250c6beba)。

假设你的目标就是 analytics 方向，你要准备的顺序或者花的时间应该是这样：SQL/R/Python + Case Study > Experiment Design > Machine Learning。所以重点就是 SQL + Case Study。我下面就把这三个主题应该如何准备给大家说一下，重点还是放在 case study 上面。

## 主要准备主题

### SQL/R/Python + Case Study

#### Google и SQL/PYTHON/R
这里主要就是考察 data munipulation，你能不能把复杂的逻辑转换到代码执行上面。

**SQL**：
SQL 我暂时没有看到特别好的资料，觉得最有用的还是地里的面经。如果真的一点都不懂的话，可以看看 w3school 上面的题目，再把 leetcode 上面 database 的题目练习一下就行。最后面试前还是得刷面经，重点是逻辑一定要清楚，边缘 case 考虑到。我遇到的 SQL 常考的有：各种 join, union/except/intersect, 各种 aggregate function（sum, count, average), case when, windows function（lag, lead, rank)。把我说的这几个都懂明白了怎么用应该应付一般的 SQL 没啥问题。不过 SQL 很多时候都是逻辑比较复杂，真正写起来并不复杂，这种只能靠多见题目了，没有啥捷径。

**Python/R**：
我主要用 python。考的题目无外乎就是把 SQL 题目再用 python 写一遍，基本都是用 pandas 来写。如果对 pandas 不太熟悉，可以看看 kaggle 上面别人用 python 写的代码，主要看他们如何做 data munipulation 那块。另外对基本的数据结构也要了解，比如什么是 list, tuple, set, dictionary。各大网站都有很多 python 的公开课，有时间就自己去上上吧，毕竟打好基础挺重要的。实在没时间就把 kaggle 别人写的代码弄明白了就够用了。

### Case Study

重中之重！这块有点像咨询公司的 case interview，也是考察能不能把问题 breakdown，能不能发散把各种情况想的比较全面。不同的是我们 ds 面 case interview 更关注从数据的角度去解决问题，从用户使用产品的 lifecycle 出发去定义 metrics。但是我还是建议去看一下咨询公司面试题目，学习一下他们答题的 structure，如何跟面试官保持一个很愉快的 conversation。这里推荐 Victor Cheng 的 case study interview，可以从喜马拉雅 fm 里面听，很适合上下班的时候听：[Victor Cheng - Case Study Interview](http://www.ximalaya.com/5269453/album/6414597?feed=reset)。

下面我来总结一下典型的 case study 常见题目以及答题思路，这类问题并没有一个统一的答案，只要是合理的就可以。

#### Diagnostic Problem

这类问题通常是发现某个 kpi 某天突然下降了，该咋办？这类问题就是考察你能不能把一个 business 问题一步一步的 breakdown 找到问题所在。一般的思路都是先从数据搜集的是否正确，是否这个 kpi 有 seasonality，这个 kpi 有哪些不同的 segment 等等这几点出发。举个最简单的例子：某社交网络发现用户使用 likes 的功能今天突然下降了 10%，你觉得是为啥？

首先你可以问面试官咱们的数据搜集的正确与否，这个功能是不是有 seasonality，是不是今天有个 special events 发生（比如自然灾害大家都断网了）。切记要 keep this as a conversation，不要你一个劲儿的在那里说说说。根据面试官给你的引导，下一步就是如何 breakdown。你可以先说 likes 下降了是指哪个部分下降了，有 friends, post, pages or events。你还可以从另外一个角度 breakdown，比如是哪个地区的 likes 下降了。记住 understand the context is very important! 不要先急着答题，要先把数据的背景了解清楚。基本你把背景了解清楚了，也就找到了问题所在了。

#### How to Measure the Success of a New Product/Feature

这类问题一般就是我想改变或者增加一个产品的功能，如何衡量是不是成功了。这种问题的思路一般都是先搞清楚产品的目标是什么。你可以问面试官：what is the goal of this product? 从目标出发先定义衡量的 metrics，然后就是做实验了，根据实验结果来判断是否成功。在定义 metrics 的时候要想的全，哪些 metrics 对你的目标是最重要的。另外也不要忘了定义 counter metrics。我在下面会用一个例子来解释定义 metrics。注意一点就是不要仍给面试官一堆 list，想 3 个最重要的就可以了。做完实验后面试官会有一些 follow up 问题，比如 metric A 增加，metric B 减少；或者 metric A 增加了 2%，那么这些情况下是否应该...



先说一下自己的情况。我自己是转专业的，没有相关的学位，国内学校普通，国外更是 3 流大学读的研究生，年纪还比较大，资质普通的不能再普通的普通人。但是我比较善于总结，比较有耐心（其实就是挂的太多了）。说这些就是希望鼓励那些转专业没有啥信心的同学们，我这么不利的情况下都可以做到，相信只要你不放弃，有策略的去准备，最后一定能有个好结果的。

广告: 以上讲的内容比较抽象，下面我结合一道经典的 recommendation system case study 面试题来做举例说明。

## 实战面试题 - 广告推荐系统设计

### Interview Question: How to design a recommendation system to optimize ads efficiency on Facebook Platform?

推荐系统问题是 case study 面试的常见内容，类似的大部分问题主要是关注在推荐系统 content relevance & personalization 的方向。而这道题中又引入了在线广告这个场景，因此考察角度会更加多样化。

这道题目中包含的 11 个 follow-ups 来自于我在工作和面试中的经验总结，基本包含了数据科学不同岗位 (Data Analyst, Data Scientist, Machine Learning Engineer) 面试中的常见考点，希望能给大家在面试备考方向上提供一些参考。

### Q1: How to define "ads efficiency"?

这一步就是我在前面提到的 "clarify questions and define metrics"。它在任何数据科学岗位的 case study 面试中都是重要环节。在很多情况下面试官甚至会故意在介绍面试题的时候不给出清晰的 metric definition，而是希望求职者主动与面试官沟通来 clarifiy 这些细节。

回到这个问题，对于 efficiency 的定义首先可以从每个广告推荐商品对应的 engagement metrics 入手，包括: impressions, clicks, conversions, conversions without cancellation 等等。

进一步地，我们可以把广告相关的 cost 引入到 efficiency 的定义，包括: Cost per Click (CPC), Cost per Acquisition (CPA), Return on Investment (ROI) 等。此外，如果求职者在广告行业有一些 domain knowledge 的话，还可以讨论一些 advanced metrics，比如 ads incremental value，即对比没有广告情况下 organic traffic 带来的 revenue 与有广告情况下整体 revenue 的增量差值。其他可以提到的影响 ads efficiency 定义的因素还包括 ads attribution logic, user lifetime value (LTV) 等。

对这个问题的讨论可以算是 Data Analyst 面试最关键的环节，它会与后续的实验设计等步骤相关联，因此讨论得会比较细致。而对于 Machine Learning Engineer 岗位的面试，我们一般不会在这一步停留过长时间。

### Q2: What data do you need?

这一步包括 feature definition 和 table schema design。在实际工作中很多情况下我们做数据分析或者建模工作所需要的数据并不是现成的，我们需要自己定义 table schema 甚至自己在产品中添加 log 来收集数据。这也是实际工作与 kaggle competitions 或 course projects 的区别之一。

Table schema design 并不难，我们需要注意结合数据内容的安全级别和数据量大小把信息分类存放。

#### Table Schema Examples

- **User profile table**
  | USER ID | USER NAME | NATIONALITY | ACCOUNT CREATION TIME |
  |---------|-----------|-------------|-----------------------|

- **Product feature table**
  | PRODUCT ID | PRICE | COLOR | TEXTURE |
  |------------|-------|-------|---------|

- **User-item activities table**
  | USER ID | PRODUCT ID | IMPRESSION | CLICK |
  |---------|------------|------------|-------|

- **Ads table**
  | CAMPAIGN ID | AD ID | PRODUCT LIST | AUDIENCE GROUP |
  |-------------|-------|--------------|----------------|
