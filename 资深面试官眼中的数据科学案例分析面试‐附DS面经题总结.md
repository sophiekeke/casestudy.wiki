


When interviewer didn't give enough hit, just make a strong assumption and ask clarify question and double confirm with them.
Usually the assumption of impact would be related to the company/org goal, topline metrics extra.
Do not stuck if he or she doesn't give you hints.



https://www.1point3acres.com/bbs/thread-799086-1-1.html

# 数据科学岗位的面试准备

数据科学岗位的面试会涉及到编程、算法、SQL、案例分析（case study）等不同内容。其中大家普遍反映最难准备的就是案例分析这类面试题目。这类问题涵盖的知识范围很广，而且根据公司和具体应聘岗位（Data Analyst、Data Scientist、Machine Learning Engineer）的不同，案例分析面试的考察点又有很大区别。这导致很多求职者在有限的备考时间内很难抓住重点。

我博士毕业后在业界工作了近十年，在硅谷一线大厂做过 Data Scientist 和 Machine Learning Engineer，以面试官和 hiring manager 的身份参加过近百场数据科学岗位面试。最近几年我也帮忙辅导过很多朋友跳槽或转行进入数据科学领域。我把这些经验总结成了这篇6千字长文分享给大家，希望能对正在求职的朋友们有所帮助。

在这篇文章中，我首先会从面试官角度解析数据科学案例分析面试的考点，然后通过一道我自己编的包含11个 follow-ups 的面试题给大家展示不同职位面试考察形式，最后会给大家提一些备考建议。

## 1. 案例分析面试考什么?

数据科学案例分析面试在不同公司的不同岗位招聘中考点区别很大，有时候甚至面试名称都不一样：

- 在 Data Analyst 或 Business Analyst 岗位面试中，它通常被叫做 case study interview，涉及的内容包括统计理论、A/B testing、实验设计、SQL、product sense 等。
- 在 Data Scientist 或 Machine Learning Engineer 面试中，它会被叫做 machine learning applications/system interview、machine learning theory interview 等等，涉及的内容包括机器学习模型知识、machine learning workflow design 等，有时也会包括一些类似于软件工程师面试中的 distributed system design 的内容。

在面试过程中，面试官会首先结合具体的产品应用场景提出一个问题，比如：

- **[Data Analyst]** How to evaluate the business impact of a new feature in Instagram Stories?
- **[Data Scientist]** How to design a user targeting system to improve email click rate?

随后求职者需要在 30-40 分钟的时间内通过与面试官的沟通给出一套完整的解决方案。在这个过程中，面试官主要考察以下 3 点：

1. **分析问题的能力 - systematic thinking**
    - 在 case study 面试中，我们第一步要做的事情就是 transfer the abstract business question to a verifiable problem with quantitative approaches。求职者需要通过与面试官的沟通来 clarify questions and define metrics。很可惜的是，很多 junior 求职者会忽视这一点，经常在面试前 5 分钟问题还没定义清楚的情况下就开始在白板上写公式。这种行为大部分情况下都是 red flag。

2. **对基础知识点的深刻理解**
    - Case study 面试在很多情况下也包含理论知识考察的部分。现在极少有公司会利用填空选择题来考察机器学习理论问题，但是面试官会在 case study 问题讨论中结合你选取的分析方法来针对一两个知识点做 deep dive。这里考察的知识点一般都是经典的机器学习基础知识，不会涉及到很复杂的概念或者最近几个月新发布的研究成果。

3. **数据系统设计能力**
    - 优秀的 case study solution 一定是建立在一套完整的分析框架基础上，它保证了我们在分析问题的时候不漏掉任何一个关键环节。这在实际工作中也是非常重要的。对于 data analysis problem，这个框架可能是 A/B testing experimental design framework；对于 machine learning modeling problem，这个框架可能是 model training workflow。建议求职者在备考时把常见的解决问题框架总结好（在后文的具体案例中我给出了 2 个例子），面试时甚至可以把这个框架直接画在白板上，然后有侧重点地进行讨论。很多朋友反映在 case study 面试时“无话可说”，出现这种问题的主要原因是面试时脑中没有一个预先总结好的框架。
