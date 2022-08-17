# EventDispatcher
*class/ Inherits from:MonoBehaviour*
        
## Description
Public/Subscribe messaging systemIs a singleton
Call EventDispatcher.Instance.AddEventListener("messageIdentifier",(Action)function) to subscribe
Call EventDispatcher.Instance.Dispatch("messageIdentifier","parametersValue1","parameterValue2") to dispatch

## Public Properties
|Property|Description|Type|
|-----------|-----------|-----------|
|EventDispatcher|Managed singleton 1 per scene|static|
|List<Delegate>>|Dataset for storing functions against an identifier|Dictionary<string,|
            
## Public Methods
|Method|Description|Returns|Parameters|Type|
|-----------|-----------|-----------|-----------|-----------|
|AddEventListener|Add a new event listener to call a function||**identifier**: <param name="func"/>, **func**: None|void|
|Dispatch|Dispatch the method calling all of the functions which are subscribed to it|The result of each of the function calls|**identifier**: The message identifier, **paramSet**: N number of params to pass into the message|List<object>|
|GetHandlerList|Get all of the functions under an identifier, has safety check in place|List of Delegate functions which are subscribed to the message|**identifier**: The message identifier|List<Delegate>|
            