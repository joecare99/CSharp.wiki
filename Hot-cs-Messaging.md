# Usage of Messaging to distribute events.

```c#
public class SomeClass : IRecipient<SomeMsg>, IDisposable
{
    private IMessenger _messenger;
    
    public UserInfoViewModel(IMessenger messenger)
    {
        _messenger = messenger;
        _messenger.Register(this);
    }

    public void Dispose()
    {
        _messenger.UnregisterAll(this);
        GC.SuppressFinalize(this); //??
    }

    public void Receive(SomeMsg message)
    {
       // do something with the message
        [...] 
    }
}
```