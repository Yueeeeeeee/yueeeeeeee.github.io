---
layout: homepage
---

## 👋 About Me

Hello, I'm Zhenrui Yue (岳真锐 in Chinese), a research scientist at [Google DeepMind](https://deepmind.google/). My research focuses on building language models and agents that can learn from interaction to solve long-horizon tasks, adapt over time, and ultimately improve themselves through the experience and feedback they generate.

I recently earned my PhD at [University of Illinois Urbana-Champaign](https://illinois.edu/), where I was advised by [Dr. Wang](https://wangdong.org/). During my doctoral studies, I also spent time as a student researcher and research intern at Google DeepMind, Meta MSL / GenAI, and NVIDIA. Prior to that, I earned my B.S. and M.S. degrees from [Technische Universität München](https://tum.de/).

## 🌋 Research Interests

My research lies at the intersection of reinforcement learning for long-horizon tasks, recursive self-improvement, and continual learning. I aim to build language agents that learn through extended interaction, accumulate knowledge and skills as their environments evolve, and ultimately generate the experience and feedback that drive their own improvement. My work and interests span three connected areas:

- **Reinforcement learning for long-horizon tasks**:
    - Efficiently consolidate RL experts into a unified model ([MRPD](https://arxiv.org/abs/2611.24059))
    - Teach agents to reason with search and other external tools ([Search-R1](https://arxiv.org/abs/2503.09516))
    - Develop stable and efficient learning signals for long-horizon decision-making, with an emphasis on credit assignment
- **Recursive self-improvement**:
    - Bridge autonomous task generation and learning so that agents self-evolve without human annotation ([Dr. Zero](https://arxiv.org/abs/2601.07055))
    - Advance reinforcement learning through hybrid latent reasoning and self-distilled token-level supervision ([HRPO](https://arxiv.org/abs/2505.18454), [SIPO](https://arxiv.org/abs/2609.36742))
    - Study how self-generated tasks, verifiable feedback, and persistent memory can enable reliable, open-ended improvement
- **Continual learning**:
    - Develop continual post-training methods that acquire new knowledge and behaviors while preserving existing capabilities
    - Improve models' use of computation and evidence at test time through search, reasoning, and test-time scaling ([Inference Scaling](https://arxiv.org/abs/2410.04343))
    - Adapt LLMs to emerging domains and tasks by learning from limited supervision & human preferences ([RAFTS](https://arxiv.org/abs/2406.09815), [RARG](https://arxiv.org/abs/2403.14952))


<!-- ## 📰 News

- **[Jul. 2026]** Dr. Zero is accepted to COLM 2026, see you in SF!
- **[Mar. 2026]** Just defended my PhD thesis🎉🎉
- **[Jan. 2026]** Check our recent efforts in data-free self-evolution: Dr. Zero!
- **[Dec. 2025]** Started as research scientist at Google DeepMind:)
- **[Sep. 2025]** HRPO is accepted to NeurIPS 2025🎉
- **[Aug. 2025]** One paper accepted to EMNLP 2025 main!
- **[Jul. 2025]** Just reached 1k citations on Google Scholar!
- **[Jun. 2025]** One paper on multimodal recommendation accepted to KDD 2025!
- **[May. 2025]** Just passed my PhD preliminary exam 🎉🎉
- **[Mar. 2025]** Check our recent efforts in integrating search into reasoning LLMs: Search-R1!
- **[Feb. 2025]** I will join Meta GenAI to work on LLM post-training in summer 2025:)
- **[Jan. 2025]** Inference scaling for long-context RAG is accepted to ICLR with oral presentation 🎉 -->

## 💼 Experience

<table style="width: 100%;">
    <tr style="border: none;">
        <td style="width: 40%; text-align: left; border: none;">
            <b>Google DeepMind</b><br/>
            <i>Research Scientist</i><br/>
        </td>
        <td style="width: 30%; text-align: left; border: none;">
            Mountain View, CA<br/>
            Dec 2025 - Present<br/>
        </td>
        <td style="width: 30%; text-align: right; border: none;">
            <img src="assets/img/gdm_logo.png" width="80%" style="display: block; margin-left: auto; margin-right: auto;">
        </td>
    </tr>
</table>

<table style="width: 100%;">
    <tr style="border: none;">
        <td style="width: 40%; text-align: left; border: none;">
            <b>Meta MSL / GenAI</b><br/>
            <i>Research Intern</i><br/>
        </td>
        <td style="width: 30%; text-align: left; border: none;">
            Menlo Park, CA<br/>
            May 2025 - Dec 2025<br/>
        </td>
        <td style="width: 30%; text-align: right; border: none;">
            <img src="assets/img/meta_logo.svg" width="72%" style="display: block; margin-left: auto; margin-right: auto;">
        </td>
    </tr>
</table>

<table style="width: 100%;">
    <tr style="border: none;">
        <td style="width: 40%; text-align: left; border: none;">
            <b>Google DeepMind</b><br/>
            <i>Student Researcher</i><br/>
        </td>
        <td style="width: 30%; text-align: left; border: none;">
            Mountain View, CA<br/>
            May 2024 - Dec 2024<br/>
        </td>
        <td style="width: 30%; text-align: right; border: none;">
            <img src="assets/img/gdm_logo.png" width="80%" style="display: block; margin-left: auto; margin-right: auto;">
        </td>
    </tr>
</table>

<table style="width: 100%;">
    <tr style="border: none;">
        <td style="width: 40%; text-align: left; border: none;">
            <b>NVIDIA</b><br/>
            <i>Research Intern</i><br/>
        </td>
        <td style="width: 30%; text-align: left; border: none;">
            Remote, IL<br/>
            May 2023 - Aug 2023<br/>
        </td>
        <td style="width: 30%; text-align: right; border: none;">
            <img src="assets/img/nvidia_logo.svg" width="80%" style="display: block; margin-left: auto; margin-right: auto;">
        </td>
    </tr>
</table>

## 📚 Recent Publications

- **Replay, Don't Resample: Off-Policy Consolidation of Long-Horizon RL Experts** \
**Zhenrui Yue\***, Gongxiaohui Chen\*, Huimin Zeng, Honglei Zhuang, Jiashuo Sun, Zhen Han, Dong Wang \
*arXiv 2026* [[Paper](https://arxiv.org/abs/2611.24059)] [[Code](https://github.com/Yueeeeeeee/MRPD)]

- **The Cartesian Shortcut: Re-evaluate Vision Reasoning in Polar Coordinate Space** \
Xia Hu, **Zhenrui Yue**, Brian Potetz, Howard Zhou, Leonidas Guibas, Chun-Ta Lu, Zhicheng Wang \
*ICLR 2027* [[Paper](https://arxiv.org/abs/2605.09883)] [[Code](https://github.com/google-deepmind/polaris-bench)]

- **Dr. Zero: Self-Evolving Search Agents without Training Data** \
**Zhenrui Yue**, Kartikeya Upasani, Xianjun Yang, Suyu Ge, Shaoliang Nie, Yuning Mao, Zhe Liu, Dong Wang \
*COLM 2026* [[Paper](https://arxiv.org/abs/2601.07055)] [[Code](https://github.com/facebookresearch/drzero)]

- **FASA: Frequency-Aware Sparse Attention** \
Yifei Wang, Yueqi Wang, **Zhenrui Yue**, Huimin Zeng, Yong Wang, Ismini Lourentzou, Zhengzhong Tu, Xiangxiang Chu, Julian McAuley \
*ICLR 2026* [[Paper](https://arxiv.org/abs/2602.03152)] [[Code](https://github.com/wangyifei0047/FASA-ICLR2026)]

- **Hybrid Latent Reasoning via Reinforcement Learning** \
**Zhenrui Yue**, Bowen Jin, Huimin Zeng, Honglei Zhuang, Zhen Qin, Jinsung Yoon, Lanyu Shang, Jiawei Han, Dong Wang \
*NeurIPS 2025* [[Paper](https://arxiv.org/abs/2505.18454)] [[Code](https://github.com/yueeeeeeee/HRPO)]

- **Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning** \
Bowen Jin, Hansi Zeng, **Zhenrui Yue**, Jinsung Yoon, Sercan Arik, Dong Wang, Hamed Zamani, Jiawei Han \
*COLM 2025* [[Paper](https://arxiv.org/abs/2503.09516)] [[Code](https://github.com/PeterGriffinJin/Search-R1)]

- **Inference Scaling for Long-Context Retrieval Augmented Generation** \
**Zhenrui Yue\***, Honglei Zhuang\*, Aijun Bai, Kai Hui, Rolf Jagerman, Hansi Zeng, Zhen Qin, Dong Wang, Xuanhui Wang, Michael Bendersky \
*ICLR 2025 (Oral)* [[Paper](https://arxiv.org/abs/2410.04343)]

- **Retrieval Augmented Fact Verification by Synthesizing Contrastive Arguments** \
**Zhenrui Yue**, Huimin Zeng, Lanyu Shang, Yifan Liu, Yang Zhang, Dong Wang \
*ACL 2024* [[Paper](https://arxiv.org/abs/2406.09815)] [[Code](https://github.com/yueeeeeeee/RAFTS)]

- **Linear Recurrent Units for Sequential Recommendation** \
**Zhenrui Yue\***, Yueqi Wang\*, Zhankui He, Huimin Zeng, Julian McAuley, Dong Wang \
*WSDM 2024* [[Paper](https://arxiv.org/abs/2310.02367)] [[Code](https://github.com/yueqirex/LRURec)]

<!-- - **LlamaRec: Two-Stage Recommendation using Large Language Models for Ranking** \
**Zhenrui Yue**, Sara Rabhi, Gabriel Moreira, Dong Wang, Even Oldridge \
*PGAI@CIKM 2023* [[Paper](https://arxiv.org/abs/2311.02089)] [[Code](https://github.com/Yueeeeeeee/LlamaRec)]

- **MetaAdapt: Domain Adaptive Few-Shot Misinformation Detection via Meta Learning** \
**Zhenrui Yue**, Huimin Zeng, Yang Zhang, Lanyu Shang, Dong Wang \
*ACL 2023 (Oral)* [[Paper](https://arxiv.org/abs/2305.12692)] [[Code](https://github.com/Yueeeeeeee/MetaAdapt)]

- **Defending Substitution-Based Profile Pollution Attacks on Sequential Recommenders** \
**Zhenrui Yue**, Huimin Zeng, Ziyi Kou, Lanyu Shang, Dong Wang \
*RecSys 2022* [[Paper](https://arxiv.org/abs/2207.11237)] [[Code](https://github.com/Yueeeeeeee/RecSys-Substitution-Defense)]

- **Contrastive Domain Adaptation for Question Answering using Limited Text Corpora** \
**Zhenrui Yue**, Bernhard Kratzwald, Stefan Feuerriegel \
*EMNLP 2021 (Oral)* [[Paper](https://arxiv.org/abs/2108.13854)] [[Code](https://github.com/Yueeeeeeee/CAQA)] -->

<!-- - **Black-Box Attacks on Sequential Recommenders via Data-Free Model Extraction** \
**Zhenrui Yue\***, Zhankui He\*, Huimin Zeng, Julian McAuley \
*RecSys 2021* [[Paper](https://arxiv.org/abs/2109.01165)] [[Code](https://github.com/Yueeeeeeee/RecSys-Extraction-Attack)] -->

&emsp;Full publication list can be found on my [Google Scholar](https://scholar.google.com/citations?user=9Iy_KmsAAAAJ).

## ✨ Miscellaneous

&emsp;**SPC / AC**: ARR (ACL, EMNLP, NAACL, etc.).

&emsp;**Reviewer**: AAAI, ARR, COLM, ICCV, ICLR, ICML, KDD, NeurIPS, TMLR, etc.

&emsp;**Teaching**: Discrete Math, Intro to Database, Machine Learning, Computer Networks.

&emsp;**Languages**: Chinese, Cantonese, English, German and a bit Spanish.

<table style="width: 100%;">
    <tr style="border: none;">
        <td style="width: 30%; text-align: left; border: none;"></td>
        <td style="width: 40%; text-align: left; border: none;">
            <script type="text/javascript" id="clstr_globe" src="//clustrmaps.com/globe.js?d=CCBG78Qfl8BwXKMGkSFsI7cO3UkNyK2gazBsjHEAJow"></script>
        </td>
        <td style="width: 30%; text-align: right; border: none;"></td>
    </tr>
</table>
