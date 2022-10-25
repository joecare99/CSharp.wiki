# CSharp - Wiki
This Repository contains my public CSharp-Projects

```mermaid
flowchart TB;
   subgraph CSharpBible
    B(CSharpBible)==>MVVM-Tutorial;
    B-->Libraries;
subgraph Calc
    F(Calc)-->Calc64;
    F-->Calc32;
end
    B-->Calc;
    B-->Graphics;
subgraph Games
    E(Games)-->Sukoban;
    E-->Tetris;
    E-->Snake;
    E-->Werner-Flaschbier;
end
    B-->Games;
   end
subgraph JC-AMS
    D(JC-AMS)==>Core;
    D-->Core.Tests;
end
    A([Home])==>CSharpBible;
    A-->JC-AMS;
    A-->C(TestStatements);

```

## [[CSharpBible]]
a collection of small programs & best practices
see here the [[MVVM-Tutorial|CSharpBible-MVVM-Tutorial]]

## [TestStatements](TestStatements)
Inspired by [MS Walkthroughs]() some tests of C#-Statemets 
categorized by there specific namespace.

## [[JC-AMS]]
The Joe Care Automation and Management System
