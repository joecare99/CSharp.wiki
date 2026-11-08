# CSharp - Wiki
This Repository contains my public CSharp-Projects

```mermaid
flowchart LR;
   subgraph CSharpBible
    B(CSharpBible)==>MVVM-Tutorial;
    B-->Libraries;
    MVVM-Tutorial-->Libraries;
    click B href "https://github.com/joecare99/CSharp/wiki/CSharpBible"
    click MVVM-Tutorial href "https://github.com/joecare99/CSharp/wiki/MVVM_Tutorial"
    click Libraries href "https://github.com/joecare99/CSharp/wiki/CSharpBible-Libraries"
subgraph Calc
    F(Calc)-->Calc64;
    F-->Calc32;
    click F href "https://github.com/joecare99/CSharp/wiki/CSharpBible-Calc"
    click Calc32 href "https://github.com/joecare99/CSharp/wiki/CSharpBible-Calc-Calc32"
    click Calc64 href "https://github.com/joecare99/CSharp/wiki/CSharpBible-Calc-Calc64"
end
    B-->Calc;
    B-->Graphics;
    click Graphics href "https://github.com/joecare99/CSharp/wiki/CSharpBible-Graphics"
subgraph Games
    E(Games)-->Sukoban;
    E-->Tetris;
    E-->Snake;
    E-->Werner-Flaschbier;
end
    B-->Games;
    Games-->Libraries;
   end
subgraph JC-AMS
    D(JC-AMS)==>Core;
    D-->Core.Tests;
end
subgraph Genealogy
    G(Genealogy)==>GenFreeWin;
    G==>WinAhnenNew;
end
subgraph Avalonia-Apps
    H(Avalonia-Apps)-->AA05-CommandPropCalc;
    H-->AA06-ValueConverter2;
    H-->Avalonia-App01;
    H-->Avalonia-App02;
end
    A([Home])==>CSharpBible;
    A-->JC-AMS;
    A-->C(TestStatements);
    A-->Avalonia-Apps;
    A-->Genealogy;
    Genealogy-->Libraries;
    Avalonia-Apps-->Libraries;
```

## [[CSharpBible]]
a collection of small programs & best practices
see here the [[MVVM-Tutorial|CSharpBible-MVVM-Tutorial]]

## C# Learning Contents

See [[CSharp-Contents]] for an overview of all `C#` learning pages and their topics.

- **new** JSON Serialization with System.Text.Json: [[CSharp-JSON-Serialization]]

## [TestStatements](TestStatements)
Inspired by [MS Walkthroughs](https://learn.microsoft.com/dotnet/csharp/tour-of-csharp/) some tests of C#-Statemets 
categorized by there specific namespace.

## [[JC-AMS]]
The Joe Care Automation and Management System

## [GenFreeWin](Genealogy-GenFreeWin) & [WinAhnenNew](Genealogy-WinAhnenNew)
[Genealogical Programms](Genealogy)<br/>
[GenFreeWin](Genealogy-GenFreeWin) is a free portation of [Gen_PlusWin](https://wiki.genealogy.net/Gen_Plus) that is abandoned.<br/>
[WinAhnenNew](Genealogy-WinAhnenNew) is a free portation of [AhnenWin](https://wiki.genealogy.net/Ahnenwin) that is also abandoned by the Author.

## [[Transpiler_pp]]
Apps & classes that supposed to convert from one programming language into another.
Among these: C#, Pascal, IEC-61131 ...

## **new** [[Avalonian_Apps]]
Apps using the [AvaloniaUI-Framework](https://avaloniaui.net/)