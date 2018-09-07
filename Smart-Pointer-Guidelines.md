This information is likely available somewhere else, but it's taken me a while to coalesce it all so I've written it all down.

Here's how we'll use C++ smart pointers in Nova:
### Function/Method Parameters
* unique_ptr
** Use when the function/method _consumes_ the pointer. An example is returning an object to a pool: The method to return the object to the pool takes ownership of the object that's pointed to, and usage of that object from the code that previously owned it is invalid
* shared_ptr
** Use when the function/method needs to use the object that's pointed to after the function/method returns, but when usage from the code that called the function/method is still valid. An example is passing resources into an object's constructor. The new object needs to use the pointed to object throughout its lifetime, and needs to ensure that the pointed to object is still alive, but using the same object from outside of the new object is still valid
* ComPtr (Windows only)
** Used for COM objects, such as all the DirectX 12 objects
* Raw pointer
** Use when the function/method only needs a reference to the object, and no other part of the class that the method is in needs to use the object being pointed to, so the lifecycle of the pointed to object won't be changed

### Function/Method return values
* unique_ptr
** The method/function doesn't need the object after it's been returned. Factory methods, or methods to retrieve objects from a pool, will likely use this
* shared_ptr
** The method/function will need the object after it's been returned. One use case is most getters - you want to provide the caller with access to the object, but you still need to hold on to it
* ComPtr (Windows only)
** COM objects, same as above. If you have a COM object, use ComPtr
* Raw pointer
** I don't expect this to be used very much, since it implies that we know how the calling code will use the returned pointer. That's almost never something we know