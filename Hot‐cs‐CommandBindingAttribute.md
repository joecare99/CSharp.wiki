# CommandBindingAttribute
--> [Code](https://github.com/joecare99/CSharp/blob/master/CSharpBible/Calc/Calc32/Visual/CommandBindingAttribute.cs)

When using a [MVVM-Pattern](MVVM) you'll have to bind the buttons to the [ICommand](CSharp-System-ICommand)-Properties of the [ViewModel](MVVM_ViewModel)
to make this a little more comfortable you can use this Attribute.
 
```c#
// ***********************************************************************
// Assembly         : MVVM-WinForms-Binding
// Author           : Joe Care
// Created          : 21-01-2025
//
// Last Modified By : Mir
// Last Modified On : 26-01-2025
// ***********************************************************************
// <copyright file="FrmMain.cs" company="JC-Soft">
//     Copyright © JC-Soft 2025
// </copyright>
// <summary></summary>
// ***********************************************************************
using System;
using System.Reflection;
using System.Windows.Forms;
using System.Windows.Input;

namespace Calc32.Visual;

[AttributeUsage(AttributeTargets.Field)]
public class CommandBindingAttribute(string cmdName) : Attribute
{
    public string CommandName { get; } = cmdName;

    public void Bind(object viewModel, Control field)
    {
        if (viewModel.GetType().GetProperty(CommandName)?.GetValue(viewModel) is ICommand cmd)
        {
            cmd.CanExecuteChanged += (s, e) => field.Enabled = cmd.CanExecute(field.Tag);
            field.Click += (s, e) => cmd.Execute(field.Tag);
            field.Enabled = cmd.CanExecute(field.Tag);
        }
    }

    public static void Commit(object obj, object dataContext)
    {
        foreach (var field in obj.GetType().GetFields(BindingFlags.NonPublic | BindingFlags.Instance))
        {
            if (GetCustomAttribute(field, typeof(CommandBindingAttribute)) is CommandBindingAttribute attr
                && field.GetValue(obj) is Control ctrl)
            {
                attr.Bind(dataContext, ctrl);
            }
        }
    }
}
```
Usage: (in the designer.cs)
``` c#
   partial class MainForm : Forms
[...]
        [CommandBinding(nameof(ICalculatorViewModel.OperationCommand))]
        private System.Windows.Forms.Button btnClear;
        [CommandBinding(nameof(ICalculatorViewModel.OperationCommand))]
        private System.Windows.Forms.Button btnClearAll;
[...]
```
and 
``` c#
       public FrmMain(ICalculatorViewModel model)
       {
           InitializeComponent();
           DataContext = model;
           DataContext.PropertyChanged += vmPropertyChanged;

           CommandBindingAttribute.Commit(this,DataContext);
       }

```