---
layout: page
title: "Research"
permalink: /research/
nav: true
nav_order: 1
---

A firm sets prices from what customers buy, and allocates internal resources from what teams report. It starts with **no prior knowledge** and must **learn from these strategic agents**. I design mechanisms that elicit near-truthful behavior while the firm learns, sacrificing as little revenue or welfare as possible.

My research builds upon my background in **learning theory**: bandits, online learning, learning in games, and reinforcement learning theory. My broader interests include information economics, queueing networks, and optimization for deep learning.

<p class="pub-legend">First author is the lead unless marked. *: co-first author; (α-β): alphabetical order; <i class="fas fa-graduation-cap author-mark" aria-hidden="true"></i>: proposed and led the project.</p>

# Mechanism Design, Pricing, and Resource Allocation
<ul class="pub-list">
{% include pubs/IAPD.md %}

{% include pubs/AdaAudit.md %}

{% include pubs/MenuPricing.md %}

{% include pubs/SocialLearning.md %}

{% include pubs/DataMarket.md %}
</ul>

# Learning Theory

## Bandits and Online Learning
<ul class="pub-list">
{% include pubs/AdvNetwork.md %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2410.03284" target="_blank" rel="noopener">uniINF: Best-of-Both-Worlds Algorithm for Parameter-Free Heavy-Tailed MABs</a>  
Yu Chen\*, Jiatai Huang\*, <strong class="author-highlight">Yan Dai&#42;</strong>, Longbo Huang.  
<em>Spotlight presentation (top 5%)</em>, ICLR'25.

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2410.03284|paper
" %}
{% endcapture %}
{% include pub-item.html venue="ICLR" year="2025" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2301.10500" target="_blank" rel="noopener">Banker Online Mirror Descent: A Universal Approach for Delayed Online Bandit Learning</a>  
Jiatai Huang\*, <strong class="author-highlight">Yan Dai&#42;</strong>, Longbo Huang.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2301.10500|paper
Slides|/files/slides_ICML23_Banker_OMD.pdf|slides
Video|https://icml.cc/virtual/2023/poster/24900|video
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2023" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2205.13450" target="_blank" rel="noopener">Variance-Aware Sparse Linear Bandits</a>  
<strong class="author-highlight">Yan Dai</strong>, Ruosong Wang, Simon S. Du.  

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
Jiatai Huang\*, <strong class="author-highlight">Yan Dai&#42;</strong>, Longbo Huang.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2201.11921|paper
Slides|/files/slides_ICML22_BoBW_Heavy_Tail_MAB.pdf|slides
Video|https://icml.cc/virtual/2022/spotlight/16610|video
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2022" content=pub %}

<!-- {% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2606.14929" target="_blank" rel="noopener">Policy Regret for Embedding Model Routing: Contextual Bandits with Low-Rank Experts</a>  
<strong class="author-highlight">Yan Dai</strong>, Negin Golrezaei, Patrick Jaillet.
{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2606.14929|paper
Blog Post|https://www.linkedin.com/posts/negin-nikki-golrezaei-b5137229_llm-rag-artificialintelligence-share-7473477046187290627-FJo2|abstract
" %}
{% endcapture %}
{% include pub-item.html venue="Working Paper" content=pub %} -->
</ul>

## Reinforcement Learning Theory
<ul class="pub-list">
{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2611.17214" target="_blank" rel="noopener">Introducing Feedback Delays to Non-Delayed Adversarial MDPs: Optimal √S and √K Dependencies in Tabular and Linear AMDPs</a>  
Aarush Kulkarni, Khang Nguyen, William Chang, <strong class="author-highlight">Yan Dai</strong><i class="fas fa-graduation-cap author-mark" title="Proposed and led the project" aria-label="Proposed and led the project" role="img"></i>.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2611.17214|paper
Slides 45min|/files/slides_Introduced_Feedback_Delays_AMDPs.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="Under Review" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2402.07082" target="_blank" rel="noopener">Refined Sample Complexity for Markov Games with Independent Linear Function Approximation</a>  
<strong class="author-highlight">Yan Dai</strong>, Qiwen Cui, Simon S. Du.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2402.07082|paper
Ext. Abstract|https://proceedings.mlr.press/v247/dai24a.html|abstract
Slides|/files/slides_COLT24_Linear_Markov_Games.pdf|slides
" %}
{% endcapture %}
{% include pub-item.html venue="COLT" year="2024" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2301.12942" target="_blank" rel="noopener">Refined Regret for Adversarial MDPs with Linear Function Approximation</a>  
(α-β)&nbsp;<strong class="author-highlight">Yan Dai</strong>, Haipeng Luo, Chen-Yu Wei, Julian Zimmert.  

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
<strong class="author-highlight">Yan Dai</strong>, Haipeng Luo, Liyu Chen.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2205.13451|paper
Slides|/files/slides_NeurIPS22_FTPL_for_AMDP.pdf|slides
Video|https://neurips.cc/virtual/2022/poster/54395|video
" %}
{% endcapture %}
{% include pub-item.html venue="NeurIPS" year="2022" content=pub %}

<!-- {% capture pub %}
<span class="pub-title">Learning Adversarial Continuous MDPs with Bandit Feedback and Unknown Transitions</span>  
Aarush Kulkarni, Khang Nguyen, Ricardo Parada, Kenny Guo, William Chang, <strong class="author-highlight">Yan Dai</strong><i class="fas fa-graduation-cap author-mark" title="Proposed and led the project" aria-label="Proposed and led the project" role="img"></i>.
{% endcapture %}
{% include pub-item.html venue="Working" content=pub %} -->

</ul>

## Optimization for Deep Learning
<ul class="pub-list">
{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2402.01567" target="_blank" rel="noopener">Understanding Adam Optimizer via Online Learning of Updates: Adam is FTRL in Disguise</a>  
Kwangjun Ahn, Zhiyu Zhang, Yunbum Kook, <strong class="author-highlight">Yan Dai</strong>.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2402.01567|paper
" %}
{% endcapture %}
{% include pub-item.html venue="ICML" year="2024" content=pub %}

{% capture pub %}
<a class="pub-title" href="https://arxiv.org/abs/2305.15287" target="_blank" rel="noopener">The Crucial Role of Normalization in Sharpness-Aware Minimization</a>  
<strong class="author-highlight">Yan Dai&#42;</strong>, Kwangjun Ahn\*, Suvrit Sra.  

{% include pub-links.html links="
Preprint|https://arxiv.org/abs/2305.15287|paper
Slides|/files/slides_NeurIPS23_Normalization_in_SAM.pdf|slides
Video|https://neurips.cc/virtual/2023/poster/69875|video
" %}
{% endcapture %}
{% include pub-item.html venue="NeurIPS" year="2023" content=pub %}
</ul>

# Professional Service
**Journal Reviewer**:
* **OR & Economics**: *Operations Research* (OR); *Mathematics of Operations Research* (MOR); *Games and Economic Behavior* (GEB).
* **Machine Learning**: *Journal of Machine Learning Research* (JMLR); *IEEE Transactions on Pattern Analysis and Machine Intelligence* (TPAMI); *Machine Learning* (MLJ); *Transactions on Machine Learning Research* (TMLR).
* **Networking & Systems**: *IEEE/ACM Transactions on Networking* (TON); *Performance Evaluation* (PEVA); *IEEE Internet of Things Journal* (IoT-J).

**Conference Reviewer**: COLT 2025; ICML 2026 (*Gold Reviewer*), 2025, 2023; NeurIPS 2026, 2025, 2024, 2023, 2022; ICLR 2027, 2025, 2024; AISTATS 2027, 2026, 2025, 2023, 2022; AAAI 2027, 2026; ALT 2023.
