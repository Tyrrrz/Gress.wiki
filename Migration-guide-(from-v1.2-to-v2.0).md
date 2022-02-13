Previously existing `ProgressManager` has been broken up in a set of independent utilities. This guide explains how to replicate the original functionality using new APIs.

# Use `Percentage` instead of `double`

Previously, Gress used the `double` type to represent percentages. Going forward, it's strongly recommended to rely on the `Percentage` type instead.

See the readme to learn how to use this new type.

# `ProgressManager` inside of a method

If you were using `ProgressManager` to split up a progress handler inside of a method using `Wrap(), then the migration path is to use the `CreateMuxer()` extension method.

**Gress v1.2**

```csharp
async Task PerformWorkAsync(IProgress<double> progress)
{
    var manager = progress.Wrap();
    var operation1 = manager.CreateOperation();
    var operation2 = manager.CreateOperation();

    // ...
}
```

**Gress v2.0**

```csharp
async Task PerformWorkAsync(IProgress<Percentage> progress)
{
    var muxer = progress.CreateMuxer();
    var progress1 = manager.CreateInput();
    var progress2 = manager.CreateInput();

    // ...
}
```

# `ProgressManager` in a view model

If you were using `ProgressManager` to track progress updates and report them on the UI, then you should now use `ProgreesContainer` in combination with `CreateMuxer().WithAutoReset()`:

**Gress v1.2**

```csharp
public class MainViewModel
{
    public IProgressManager ProgressManager { get; } = new ProgressManager();
    public ICommand ExecuteOperationCommand { get; }

    public MainViewModel()
    {
        ExecuteOperationCommand = new RelayCommand(ExecuteOperation);
    }

    public async void ExecuteOperation()
    {
        using (var operation = ProgressManager.CreateOperation())
        {
            for (var i = 1; i <= 100; i++)
            {
                await Task.Delay(200);
                operation.Report((i + 1) / 100);
            }
        }
    }
}
```

**Gress v2.0**

```csharp
public class MainViewModel
{
    private readonly AutoResetProgressMuxer _progressMuxer;

    public ProgressContainer<Percentage> Progress { get; } = new();
    public ICommand ExecuteOperationCommand { get; }

    public MainViewModel()
    {
        _progressMuxer = Progress.CreateMuxer().WithAutoReset();
        ExecuteOperationCommand = new RelayCommand(ExecuteOperation);
    }

    public async void ExecuteOperation()
    {
        using (var progress = _progressMuxer.CreateInput().ToDisposable())
        {
            for (var i = 1; i <= 100; i++)
            {
                await Task.Delay(200);
                progress .Report(Percentage.FromValue(i));
            }
        }
    }
}
```