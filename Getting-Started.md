There are a few important steps to get out of the way when integrating the Meniga iOS SDK with your app. Follow these instructions to ensure that you will have a smooth integration experience.

## Meniga iOS SDK

### Objective-c Project

First, download the current iOS SDK from our SDK download page and include *`MenigaSDK.framework`* in your Xcode project.

Import the MenigaSDK:

```objectivec
#import <MenigaSDK/Meniga.h>
```

### Swift Project

Since the Meniga iOS SDK is written in objective-c you have to do a couple of additional steps when importing it in a Swift based project.

After adding the framework to the project you should create a bridging header. Create a header file and name it *`MenigaSDK-Bridging-header.h`*. Import the Meniga framework in the bridging header
```objectivec
#import <MenigaSDK/Meniga.h>
```
In the project settings add the bridging header name to *`Objective-C Bridging Header`* field under the *`Swift Compiler`* settings. In this case it would be *`<yourProjectDir>/MenigaSDK-Bridging-header.h`*

To avoid runtime crashes you will have to add *`-ObjC`* under *`Other Linker Flags`* in the Linking section of the project settings.

After this you should be able to use the framework from any swift file without import statement.

## Initialize the SDK

To initialize the Meniga SDK you must add the following in you AppDelegates *`application:didFinishLaunchingWithOptions:`*

```objectivec
[Meniga setApiURL@"Your-API-base-URL"];
```

This initializes the SDK and points it to the correct base URL for consuming the Meniga Web API.

Additionally, if your endpoints are distributed across several URLs you can add a base URL for a specific module or class:

```objectivec
[Meniga setApiURL@"Your-API-base-URL" forClass:[MNFTransaction class]];
```

This will point all requests made from the MNFTransaction class to the specified base URL.

## Authentication

The MenigaSDK provides in interface for injecting authorization tokens into the HTTP header fields and cookies.

To utilize this feature you will have to implement and register the *`MNFAuthenticationProviderProtocol`* interface.
The interface consists of two required methods.

```objectivec
-(NSDictionary*)getHeaders;
```
and
```objectivec
-(NSArray <NSHTTPCookie*> *)getCookies;
```

The SDK will call the methods for header information in all the HTTP requests. Please read the [authentication](authentication.md) section for further details.


## Jobs

All requests performed with the Meniga SDK are executed asynchronously on a background thread. For increased flexibility there are two ways to access asynchronous responses from requests.

The first is with block based completion handlers. The method is executed in the background and a completion is called when the request returns. **All completion blocks are executed on the main thread**

```objectivec
[MNFTransaction fetchWithId:@(123) completion:^(MNFTransaction *result, NSError *error){
  if(error == nil){
    NSLog(@"We got a transaction: %@", result);
  }
  else{
    NSLog(@"We got an error: %@", error);
  }
  }];
```

The second way of performing a request is by using MNFJob as a pointer to the asynchronous request. With a job object you can access the results of a request in three ways.
- You can always check the completed property of the job and access it's result, metadata and error.
- You can also pass in a completion handler to handle completion either on the background thread the request was made on or on the main thread.
- The third is setting a delegate on the job and accessing the response through delegate methods.

```objectivec
MNFJob *job = [MNFTransaction fetchWithId:@(123) completion:nil];

//First option, check if completed
if ([job isCompleted]) {
  NSLog(@"Job returns result: %@",job.result);
  NSLog(@"Job returns metadata: %@",job.metaData);
  NSLog(@"Job returns error: %@",job.error);
}

//Second option, pass completion handler.
[job handleCompletion:^(id _Nullable result, id _Nullable metaData, NSError * _Nullable error) {
  NSLog(@"Job returns result: %@",result);
  NSLog(@"Job returns metadata: %@",metaData);
  NSLog(@"Job returns error: %@",error);
  }];

//Third option, delegate methods
@interface MyObject : NSObject <MNFJobDelegate> //Set this in your object interface.
job.delegate = self; //Set this in your object implementation where you created the job.
-(void)job:(MNFJob*)job didCompleteOnMainThreadWithResult:(id _Nullable)result metaData:(id _Nullable)metaData error:(NSError* _Nullable)error {
  NSLog(@"Job returns result: %@",result);
  NSLog(@"Job returns metadata: %@",metaData);
  NSLog(@"Job returns error: %@",error);
} //Implement this method in your object implementation.
```
The benefit of a request that returns a job instead of a passing a completion handler is that you can cancel the job if it has not completed, thereby cancelling the url request. You can also access the response of the request in a different lexical scope by using a pointer to the job.

```objectivec
MNFJob *job = [MNFTransaction fetchWithId:@(123)];
[job cancel];
```
