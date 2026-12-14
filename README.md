<div align="center">

# **`Awesome`** Software [Testing](https://wikipedia.org/wiki/Software_testing) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) 
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]() 
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefence"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
flowchart TB
    ROOT["Software Testing Types"]

    ROOT --> LEVEL["By Testing Level"]
    ROOT --> METHOD["By Test Design / Visibility"]
    ROOT --> PURPOSE["By Objective"]
    ROOT --> EXEC["By Execution"]
    ROOT --> CHANGE["By Change / Release"]

    LEVEL --> UNIT["Unit Testing"]
    LEVEL --> INTEGRATION["Integration Testing"]
    LEVEL --> SYSTEM["System Testing"]
    LEVEL --> ACCEPTANCE["Acceptance Testing / UAT"]

    METHOD --> BLACK["Black-box Testing"]
    METHOD --> WHITE["White-box Testing"]
    METHOD --> GREY["Grey-box Testing"]

    BLACK --> EQUIV["Equivalence Partitioning"]
    BLACK --> BOUNDARY["Boundary Value Analysis"]
    BLACK --> DECISION["Decision Tables / State Transitions"]
    WHITE --> COVERAGE["Statement / Branch / Path Coverage"]

    PURPOSE --> FUNCTIONAL["Functional Testing"]
    PURPOSE --> NONFUNCTIONAL["Non-functional Testing"]

    FUNCTIONAL --> API["API / UI / End-to-end"]
    FUNCTIONAL --> CONTRACT["Contract / Business Rules"]

    NONFUNCTIONAL --> PERFORMANCE["Performance: Load / Stress / Soak"]
    NONFUNCTIONAL --> SECURITY["Security: SAST / DAST / Penetration"]
    NONFUNCTIONAL --> USABILITY["Usability / Accessibility"]
    NONFUNCTIONAL --> RELIABILITY["Reliability / Recovery / Compatibility"]

    EXEC --> MANUAL["Manual Testing"]
    EXEC --> AUTOMATED["Automated Testing"]
    EXEC --> STATIC["Static Testing: Reviews / Analysis"]
    EXEC --> DYNAMIC["Dynamic Testing: Running Software"]

    CHANGE --> SMOKE["Smoke Testing"]
    CHANGE --> SANITY["Sanity Testing"]
    CHANGE --> REGRESSION["Regression Testing"]
    CHANGE --> RETEST["Confirmation / Re-testing"]
    CHANGE --> EXPLORATORY["Exploratory Testing"]

    classDef root fill:#17365d,color:#fff,stroke:#17365d,stroke-width:2px
    classDef category fill:#dbeafe,color:#172554,stroke:#2563eb,stroke-width:1.6px
    classDef leaf fill:#f8fafc,color:#111827,stroke:#94a3b8,stroke-width:1px

    class ROOT root
    class LEVEL,METHOD,PURPOSE,EXEC,CHANGE category
    classDef leaf fill:#f8fafc,color:#111827,stroke:#94a3b8

    class UNIT,INTEGRATION,SYSTEM,ACCEPTANCE leaf
    class BLACK,WHITE,GREY,EQUIV,BOUNDARY,DECISION,COVERAGE leaf
    class FUNCTIONAL,NONFUNCTIONAL,API,CONTRACT leaf
    class PERFORMANCE,SECURITY,USABILITY,RELIABILITY leaf
    class MANUAL,AUTOMATED,STATIC,DYNAMIC leaf
    class SMOKE,SANITY,REGRESSION,RETEST,EXPLORATORY leaf
```

## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## 

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-software-testing/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-software-testing-)
