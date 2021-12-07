# Welcome to the NetMsixUpdaterFormsComponent wiki!
A component for Windows Forms using NetMsixUpdater to implement updates to Forms apps more fast.

## Use Example
```csharp
public partial class Form1 : Form
{
    private Forms.UpdateForm updateForm { get; }

    public Form1()
    {
        InitializeComponent();

        updateForm = new(new(Assembly.GetExecutingAssembly(), Consts.YAML_UPDATE_PATH));
    }

    private void Form1_Load(object sender, EventArgs e)
    { 
        lblAssemblyVersion.Text = string.Format(lblAssemblyVersion.Text, 
            Assembly.GetExecutingAssembly().GetName().Version);
        lblUpdated.Text = string.Format(lblUpdated.Text, updateForm.msixUpdater.hasUpdated.ToString());
    }

    private void btnSearchUpdate_Click(object sender, EventArgs e) => updateForm.Start();
}
```
## Wiki sections
1. [Instalation](https://github.com/LuanRoger/NetMsixUpdaterFormsComponent/wiki/2.-Instalation)
2. [UpdateForm](https://github.com/LuanRoger/NetMsixUpdaterFormsComponent/wiki/3.-UpdateForm)
3. [MandatoryType](https://github.com/LuanRoger/NetMsixUpdaterFormsComponent/wiki/4.-MandatoryType)

### See also in [NuGet](https://www.nuget.org/packages/NetMsixUpdaterFormsComponent)