---
layout: page
title: "Publications"
permalink: /publications/
nav: true
nav_order: 1
---

Check my [Google Scholar profile](https://scholar.google.com/citations?user=gkG4z3IAAAAJ) for more information! (* stands for equal contribution.)

# Mechanism Design, Pricing, and Resource Allocation
<ul class="pub-list">
{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2507.09473" target="_blank" rel="noopener">Efficiency, Feasibility, Incentive-Awareness in Constrained Online Resource Allocation</a>  
**<span class="author-highlight">Yan Dai</span>**, Negin Golrezaei, Patrick Jaillet.  
**Major Revision at *Operations Research*.**  
Early version accepted to NeurIPS 2025 <span class="pub-secondary">(under the title "Incentive-Aware Dynamic Resource Allocation under Long-Term Cost Constraints").</span><br>
**<font color="red">1st place</font>** in ACM Student Research Competition (SRC), SIGMETRICS 2025.  
<details markdown="block">
<summary>Other presentations</summary>

* As an invited speaker, [*Peking University CFCS Peer Talk*](https://cfcs.pku.edu.cn/english/events/cs_peer_talks/424bb2b95ccb4fc48edb29673ad9686e.htm), Beijing, China (Nov 2026)
* As an invited speaker, [*Tsinghua University IIIS Seminar*](https://iiis.tsinghua.edu.cn/info/1044/5051.htm), Beijing, China (Nov 2026)
* [*Asia-Pacific Operations Research Societies (APORS) Youth Forum*](http://apors.org/apors-youth-forum-2026/), Singapore (Nov 2026)
* [*Cornell ORIE Young Researchers Workshop*](https://www.duffield.cornell.edu/orie/young-researchers-workshop/), Ithaca, NY (Oct 2026)
* As a finalist, [*Citadel Securities PhD Summit*](https://www.citadelsecurities.com/careers/programs-and-events/phd-summit/), Miami, FL (Apr 2026)
* As a finalist, [*TwoSigma PhD Fellowship Final Presentation*](https://www.linkedin.com/posts/two-sigma-investments_two-sigma-2025-phd-fellowship-activity-7432484564134051842-6gzN), New York, NY (Feb 2026)
* As an invited speaker, [*International Seminar on Foundational AI*](https://mp.weixin.qq.com/s/9w8J2LiC0Ocn69-Y5vAM3w), online (Nov 2025)
* [*MIT CSAIL Machine Learning Tea Talk*](https://www.csail.mit.edu/event/ml-tea-pddl-instruct-enhancing-symbolic-planning-capabilities-llms-through-logical-chain), Cambridge, MA (Nov 2025)
* As an invited speaker, [*UMass Amherst Theory Seminar*](https://theory.cs.umass.edu/seminar-f25#incentive-aware-dynamic-resource-allocation-under-long-term-cost-constraints), Amherst, MA (Oct 2025)
* As an invited talk, [*INFORMS Annual Meeting*](https://meetings.informs.org/wordpress/annual2025/agenda/), Atlanta, GA (Oct 2025)
* MIT Operations Research Student Seminar, Cambridge, MA (Sep 2025)
</details>
{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2507.09473|paper
Slides 60m|/files/slides_NeurIPS25_Online_LP_Strategic_Agents.pdf|slides
Slides 15m|/files/slides_NeurIPS25_Online_LP_Strategic_Agents_Short.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="NeurIPS" year="2025" note="Major @ OR" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2502.08412" target="_blank" rel="noopener">Non-Monetary Mechanism Design without Priors: Achieving Efficiency via Adaptive Costly Audits</a>  
**<span class="author-highlight">Yan Dai</span>**, Moïse Blanchard, Patrick Jaillet.  
**Major Revision at *Operations Research*.**  
Early version accepted to COLT 2025 <span class="pub-secondary">(under the title "Non-Monetary Mechanism Design without Distributional Information: Using Scarce Audits Wisely").</span>

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2502.08412|paper
Ext. Abstract|https://proceedings.mlr.press/v291/dai25a.html|abstract
Slides|/files/slides_COLT25_Mech_Design_via_Audits.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="COLT" year="2025" note="Major @ OR" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2611.10345" target="_blank" rel="noopener">The Power of Two Choices in Dynamic Pricing: As Good As Full Feedback, Instance-Wise</a>  
**<span class="author-highlight">Yan Dai</span>**, Tao Lin, Aleksandrs Slivkins.
{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2611.10345|paper
Slides|/files/slides_Power_of_Two_Choices.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="Under Review" content=pub %}


{% capture pub %}
<span class="pub-title">The Speed of Social Learning with Pricing</span>  
**<span class="author-highlight">Yan Dai</span>**, Nicole Immorlica, Brendan Lucier, Aleksandrs Slivkins.
{% endcapture %}
{% include pub-item.html venue="Working Paper" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2606.12260" target="_blank" rel="noopener">Market Design for AI: Beyond the Copyright Binary</a>  
**<span class="author-highlight">Yan Dai</span>**, Maryam Farboodi, Negin Golrezaei, Sepehr Shahshahani.  
Early version accepted to 2026 M&SOM Service Operations SIG (acceptance rate: **10/96**).
<details markdown="block">
<summary>Other presentations</summary>

* As an invited talk, [*INFORMS Annual Meeting*](https://meetings.informs.org/wordpress/annual/), San Francisco, CA (Nov 2026)
* [*Eleventh Marketplace Innovation Workshop*](https://marketplaceinnovation.net/), online (May 2026)
</details>
{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2606.12260|paper
Blog Post|https://www.linkedin.com/posts/negin-nikki-golrezaei-b5137229_market-design-in-the-age-of-ai-key-insights-activity-7470655805696966656-sxvN|abstract
Slides 30m|/files/slides_GenAI_Data_Market.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="Working Paper" content=pub %}
</ul>

# Bandits and Online Learning Theory
<ul class="pub-list">
{% capture pub %}
<a class="pub-title" href="https://dl.acm.org/doi/10.1145/3700413" target="_blank" rel="noopener">Adversarial Network Optimization under Bandit Feedback: Maximizing Utility in Non-Stationary Multi-Hop Networks</a>  
**<span class="author-highlight">Yan Dai</span>** and Longbo Huang.  
In *Proceedings of the ACM on Measurement and Analysis of Computing Systems*, 8(3):31 2024.  
**<font color="red">Best Paper Award</font>** of **ACM SIGMETRICS 2025**.

{% include pub-links.html links="
Journal|https://dl.acm.org/doi/10.1145/3700413|paper
Ext. Abstract|https://dl.acm.org/doi/10.1145/3726854.3727270|abstract
Slides 20m|/files/slides_SIGMETRICS25_ANO_Bandit_Feedback.pdf|slides
Video 5m|https://youtu.be/DY2Qdu-Gk_8?si=9MKIHiEjfr0beQi4|video
" %}
{% endcapture %}
{% include pub-item.html venue="SIGMETRICS" year="2025" note="Best Paper Award" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2410.03284" target="_blank" rel="noopener">uniINF: Best-of-Both-Worlds Algorithm for Parameter-Free Heavy-Tailed MABs</a>  
Yu Chen\*, Jiatai Huang\*, **<span class="author-highlight">Yan Dai*</span>**, Longbo Huang.

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2410.03284|paper
" %}
{% endcapture %}
{% include pub-item.html venue="ICLR" year="2025" note="Spotlight (top 5%)" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2301.10500" target="_blank" rel="noopener">Banker Online Mirror Descent: A Universal Approach for Delayed Online Bandit Learning</a>  
Jiatai Huang\*, **<span class="author-highlight">Yan Dai*</span>**, Longbo Huang.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2301.10500|paper
Slides|/files/slides_ICML23_Banker_OMD.pdf|slides
Video|https://icml.cc/virtual/2023/poster/24900|video
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2023" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2205.13450" target="_blank" rel="noopener">Variance-Aware Sparse Linear Bandits</a>  
**<span class="author-highlight">Yan Dai</span>**, Ruosong Wang, Simon S. Du.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2205.13450|paper
Slides 60m|/files/slides_ICLR23_Variance_Aware_Sparse_LinBandits.pdf|slides
Slides 5m|/files/slides_ICLR23_Variance_Aware_Sparse_LinBandits_Short.pdf|slides
Video|https://iclr.cc/virtual/2023/poster/11675|video
" %}
{% endcapture %}
{% include pub-item.html venue="ICLR" year="2023" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2201.11921" target="_blank" rel="noopener">Adaptive Best-of-Both-Worlds Algorithm for Heavy-Tailed Multi-Armed Bandits</a>  
Jiatai Huang\*, **<span class="author-highlight">Yan Dai*</span>**, Longbo Huang.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2201.11921|paper
Video|https://icml.cc/virtual/2022/spotlight/16610|video
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2022" content=pub %}

<!-- {% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2606.14929" target="_blank" rel="noopener">Policy Regret for Embedding Model Routing: Contextual Bandits with Low-Rank Experts</a>  
**<span class="author-highlight">Yan Dai</span>**, Negin Golrezaei, Patrick Jaillet.
{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2606.14929|paper
Blog Post|https://www.linkedin.com/posts/negin-nikki-golrezaei-b5137229_llm-rag-artificialintelligence-share-7473477046187290627-FJo2|abstract
" %}
{% endcapture %}
{% include pub-item.html venue="Working Paper" content=pub %} -->
</ul>

# Reinforcement Learning Theory
<ul class="pub-list">
{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2611.17214" target="_blank" rel="noopener">Introducing Feedback Delays to Non-Delayed Adversarial MDPs: Optimal √S and √K Dependencies in Tabular and Linear AMDPs</a>  
Aarush Kulkarni, Khang Nguyen, William Chang, **<span class="author-highlight">Yan Dai</span>**.
{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2611.17214|paper
Slides 45min|/files/slides_Introduced_Feedback_Delays_AMDPs.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="Under Review" note="Mentoring Project" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2402.07082" target="_blank" rel="noopener">Refined Sample Complexity for Markov Games with Independent Linear Function Approximation</a>  
**<span class="author-highlight">Yan Dai</span>**, Qiwen Cui, Simon S. Du.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2402.07082|paper
Ext. Abstract|https://proceedings.mlr.press/v247/dai24a.html|abstract
Slides|/files/slides_COLT24_Linear_Markov_Games.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="COLT" year="2024" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2301.12942" target="_blank" rel="noopener">Refined Regret for Adversarial MDPs with Linear Function Approximation</a>  
**<span class="author-highlight">Yan Dai</span>**, Haipeng Luo, Chen-Yu Wei, Julian Zimmert.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2301.12942|paper
Slides 60m|/files/slides_ICML23_Linear_AMDP.pdf|slides
Slides 5m|/files/slides_ICML23_Linear_AMDP_Short.pdf|slides
Video|https://icml.cc/virtual/2023/poster/24760|video
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2023" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2205.13451" target="_blank" rel="noopener">Follow-the-Perturbed-Leader for Adversarial Markov Decision Processes with Bandit Feedback</a>  
**<span class="author-highlight">Yan Dai</span>**, Haipeng Luo, Liyu Chen.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2205.13451|paper
Slides|/files/slides_NeurIPS22_FTPL_for_AMDP.pdf|slides
Video|https://neurips.cc/virtual/2022/poster/54395|video
" %}
{% endcapture %}
{% include pub-item.html venue="NeurIPS" year="2022" content=pub %}

<!-- {% capture pub %}
<span class="pub-title">Learning Adversarial Continuous MDPs with Bandit Feedback and Unknown Transitions</span>  
Aarush Kulkarni, Khang Nguyen, Ricardo Parada, Kenny Guo, William Chang, **<span class="author-highlight">Yan Dai</span>**.
{% endcapture %}
{% include pub-item.html venue="Working" note="Mentoring Project" content=pub %} -->

</ul>

# Optimization for Deep Learning
<ul class="pub-list">
{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2402.01567" target="_blank" rel="noopener">Understanding Adam Optimizer via Online Learning of Updates: Adam is FTRL in Disguise</a>  
Kwangjun Ahn, Zhiyu Zhang, Yunbum Kook, **<span class="author-highlight">Yan Dai</span>**.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2402.01567|paper
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2024" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2305.15287" target="_blank" rel="noopener">The Crucial Role of Normalization in Sharpness-Aware Minimization</a>  
**<span class="author-highlight">Yan Dai*</span>**, Kwangjun Ahn\*, Suvrit Sra.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2305.15287|paper
Slides|/files/slides_NeurIPS23_Normalization_in_SAM.pdf|slides
Video|https://neurips.cc/virtual/2023/poster/69875|video
" %}
{% endcapture %}
{% include pub-item.html venue="NeurIPS" year="2023" content=pub %}
</ul>
