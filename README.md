<div align="center">

<img src="assets/banner.svg" alt="Azyrrec: maths, code, markets. Sample paths of geometric Brownian motion." width="100%"/>

<a href="https://bhavanmath.github.io">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=17&duration=3200&pause=1100&color=A78BFA&center=true&vCenter=true&width=640&height=32&lines=Maths+%C2%B7+Code+%C2%B7+Markets;Learning+C%2B%2B+from+first+principles;Reading+probability+for+quant+finance;%3CYOUR_FAVOURITE_THING_TO_SAY%3E" alt="rotating one-liners"/>
</a>

<p>
  <a href="https://bhavanmath.github.io"><img src="https://img.shields.io/badge/portfolio-bhavanmath.github.io-a78bfa?style=flat-square&labelColor=0b0d17" alt="portfolio"/></a>
  <a href="mailto:YOUR_EMAIL@example.com"><img src="https://img.shields.io/badge/mail-say%20hello-22d3ee?style=flat-square&labelColor=0b0d17&logo=gmail&logoColor=white" alt="email"/></a>
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN"><img src="https://img.shields.io/badge/linkedin-connect-f472b6?style=flat-square&labelColor=0b0d17&logo=linkedin&logoColor=white" alt="linkedin"/></a>
  <a href="https://x.com/YOUR_HANDLE"><img src="https://img.shields.io/badge/x-follow-8b93ad?style=flat-square&labelColor=0b0d17&logo=x&logoColor=white" alt="x"/></a>
</p>

</div>

<br/>

## ∫ whoami

```cpp
// about.cpp: compiles on a good day

struct Human {
    std::string handle   = "Azyrrec";
    std::string from     = "<CITY, COUNTRY>";
    std::string studying = "<DEGREE> @ <UNIVERSITY>";

    std::vector<std::string> obsessions = {
        "probability", "linear algebra", "algorithms",
        "the physics of small, noisy things"
    };

    std::string lookingFor = "<INTERNSHIPS / COLLABS / OPEN-SOURCE / ...>";
};

int main() {
    Human me;
    while (curious(me)) {
        read(); derive(); build(); break_it(); fix_it();
    }
    return 0;   // unreachable, by design
}
```

<br/>

## ∂ the only equation on this page

<div align="center">

$$dS_t = \mu S_t\,dt + \sigma S_t\,dW_t \quad\Longrightarrow\quad S_t = S_0\exp\!\Big(\big(\mu - \tfrac{\sigma^2}{2}\big)t + \sigma W_t\Big)$$

</div>

Geometric Brownian motion, the model behind the banner. That $-\sigma^2/2$ is the Itô correction: the point where ordinary calculus stops behaving and the fun starts. *(Swap in your own favourite equation any time.)*

<br/>

## λ the plan, drawn as a DAG

```mermaid
flowchart LR
    LA["Linear Algebra"] --> P["Probability<br/>MIT 6.041"]
    P --> SC["Stochastic Calculus"]
    SC --> QF["Quant Finance"]
    CPP["C++<br/>from first principles"] --> QF

    classDef now fill:#a78bfa,stroke:#7c5cf0,color:#0b0d17,stroke-width:1.5px;
    classDef next fill:#0b0d17,stroke:#22d3ee,color:#22d3ee,stroke-width:1.5px,stroke-dasharray:4 3;
    class LA,P,CPP now
    class SC,QF next
```

<sub>filled = in progress &nbsp;·&nbsp; dashed = up next &nbsp;·&nbsp; edit the nodes to match reality</sub>

<br/>

## ∑ state vector

| symbol | now |
|:------:|:----|
| **∫** | studying **probability** (MIT 6.041), continuous random variables and friends |
| **λ** | learning **C++** properly, from the ground up |
| **∑** | building [my portfolio](https://bhavanmath.github.io) and `<CURRENT_PROJECT>` |
| **∂** | ask me about `<TOPIC_1>`, `<TOPIC_2>`, `<TOPIC_3>` |
| **π** | fun fact: `<A_SURPRISING_FACT_ABOUT_YOU>` |
| **∞** | reach me at `<EMAIL / DISCORD>`; replies in finite time |

<br/>

## ⚙ toolbox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cpp,py,js,html,css,git,linux,vim&theme=dark&perline=8">
  <img src="https://skillicons.dev/icons?i=cpp,py,js,html,css,git,linux,vim&theme=light&perline=8" alt="C++, Python, JavaScript, HTML, CSS, Git, Linux, Vim"/>
</picture>

<img src="https://img.shields.io/badge/LaTeX-TikZ-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX and TikZ"/>
<img src="https://img.shields.io/badge/%2B-%3CYOUR__TOOL%3E-8b93ad?style=flat-square" alt="your tool here"/>

<br/>

## [1] references

| ref | project | what it is | stack |
|:---:|:--------|:-----------|:------|
| [1] | [**portfolio**](https://bhavanmath.github.io) | my corner of the internet for maths, science and code | HTML · CSS · JS |
| [2] | [`<REPO_NAME>`](https://github.com/bhavanmath/REPO_NAME) | `<ONE-LINE DESCRIPTION>` | `<STACK>` |
| [3] | [`<REPO_NAME>`](https://github.com/bhavanmath/REPO_NAME) | `<ONE-LINE DESCRIPTION>` | `<STACK>` |
| [4] | [`<REPO_NAME>`](https://github.com/bhavanmath/REPO_NAME) | `<ONE-LINE DESCRIPTION>` | `<STACK>` |

<sub>Cite generously. Fork responsibly.</sub>

<br/>

<details>
<summary><b>empirical data</b> &nbsp;<sub>(n = every commit I've made)</sub></summary>

<br/>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=bhavanmath&show_icons=true&hide_border=true&bg_color=00000000&title_color=a78bfa&icon_color=22d3ee&text_color=8b949e&ring_color=f472b6" height="165" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=bhavanmath&layout=compact&hide_border=true&bg_color=00000000&title_color=a78bfa&text_color=8b949e" height="165" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=bhavanmath&hide_border=true&background=00000000&ring=a78bfa&fire=f472b6&currStreakLabel=22d3ee&sideLabels=8b949e&currStreakNum=8b949e&sideNums=8b949e&dates=6e7891" alt="Contribution streak"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=bhavanmath&bg_color=00000000&color=8b949e&line=a78bfa&point=22d3ee&area=true&area_color=a78bfa&hide_border=true" width="100%" alt="Contribution activity graph"/>

</div>

</details>

<br/>

<div align="center">

<img src="assets/footer.svg" alt="A normal distribution with a marker at the mean: you are here." width="100%"/>

<sub><code>E[ this visit ] &gt; 0</code>. Thanks for stopping by.</sub>

</div>
