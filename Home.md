# CSharp - Wiki
This Repository contains my public CSharp-Projects

```mermaid
flowchart TD;
    A([Home])==>B(CSharpBible);
   subgraph CSharpBible
    B==>MVVM-Tutorial;
    B-->Libraries;
    B-->Calc;
    B-->Graphics;
    B-->Games;
   end
    A-->C(TestStatements);
    A-->D(JC-AMS);
subgraph JC-AMS
    D==>Core;
    D-->Core.Tests;
end
```

## [[CSharpBible]]
a collection of small programs & best practices
see here the [[MVVM-Tutorial|CSharpBible-MVVM-Tutorial]]

## [TestStatements](TestStatements)
Inspired by [MS Walkthroughs]() some tests of C#-Statemets 
categorized by there specific namespace.

## [[JC-AMS]]
The Joe Care Automation and Management System
