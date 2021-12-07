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