In order to use the Meniga SDK you need to authenticate and pass authentication information to the SDK. The method of authentication is left to the user to implement. All that is needed is to implement and register the *`MNFAuthenticationProviderProtocol`* interface. This is done by implementing two required methods

```objectivec
-(NSDictionary*)getHeaders;
```
and
```objectivec
-(NSArray <NSHTTPCookie*> *)getCookies;
```

The Meniga SDK will then call on these methods and add any results you put in them to each url request. Here is an example of authentication with the SDK using JSON web tokens.

```objectivec
@interface MENIGAAuthenticationProvider : NSObject <MNFAuthenticationProviderProtocol>

@end
```

```objectivec
@implementation MENIGAAuthenticationProvider {
  NSString *_accessToken;
  NSString *_refreshToken;
}

-(void)authenticateWithUsername:(NSString*)username password:(NSString*)password {

    NSURLSession *session = [NSURLSession sessionWithConfiguration:[NSURLSessionConfiguration defaultSessionConfiguration]];
    NSData *jsonData = [NSJSONSerialization dataWithJSONObject:@{@"username":username,@"password":password} options:0 error:nil];
    NSURL *url = [NSURL URLWithString:[NSString stringWithFormat:@"%@/authentication", [Meniga apiURL]]];
    NSDictionary *headers = [NSDictionary dictionaryWithObjectsAndKeys:@"true", @"X-XSRF-Header", nil];
    NSURLRequest *request = [self urlRequestWithURL:url httpMethod:@"POST" httpHeaders:headers parameters:postData];
    NSURLSessionDataTask *task = [session dataTaskWithRequest:request completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {

        if (error == nil) {
          //No error, authentication was successful
          NSDictionary *dict = [NSJSONSerialization JSONObjectWithData:data options:0 error:nil];
          _accessToken = [dict objectForKey:@"accessToken"];
          _refreshToken = [dict objectForKey:@"refreshToken"];
        }
        else {
          //Authentication failed, check username and password.
        }

    }];
}

-(NSDictionary*)getHeaders {
  NSString *authString = [NSString stringWithFormat:@"Bearer %@",_accessToken];

  return @{@"X-XSRF-Header":@"true",
           @"Content-type":@"application/json",
           @"Authorization":authString};
}
-(NSArray <NSHTTPCookie*> *)getCookies {
    return nil;
}

@end
```

Then register your authentication provider somewhere in your app f.x. in *`AppDelegates.m`*

```objectivec
MENIGAAuthenticationProvider *provider = [[MENIGAAuthenticationProvider alloc] init];
[Meniga setAuthenticationProvider:provider];
```

You can also set different authentication providers for each class if they require different methods of authentication.

```objectivec
[Meniga setAuthenticationProvider:authProviderForOffers forClass:[MNFOffer class]];
```

Here you can see how authentication is first done via a separate network call, tokens are retrieved, stored and provided in the 'getHeaders' method. Each time the SDK performs a URL request it will call the 'getHeaders' method of this authentication provider and add the header dictionary to the url request. In the same way cookies can be retrieved from an authentication check and stored for later use. The cookies can then be passed to the SDK via the 'getCookies' method.

There is also the optional method of modifying requests before they are sent. This can be useful f.x. to check tokens or redirecting one specific request. Here is an example of how an access token expiry is checked and replaced if expired before sending the request through to the network.

```objectivec
-(void)prepareRequest:(NSURLRequest *)preRequest withCompletion:(void (^)(NSURLRequest *))completion {
    [completion copy];

    __block NSURLRequest *blockRequest = preRequest;

    NSString *accessToken = [MENIGAUserDefaults accessToken];
    if([self p_checkAccessTokenExpiry:accessToken]) {
        [MENIGAAuthentication refreshTokens:^(NSError *theError) {
            NSDictionary *headers = [self getHeaders];
            NSMutableDictionary *httpHeaders = [blockRequest.allHTTPHeaderFields mutableCopy];
            [httpHeaders addEntriesFromDictionary:headers];
            NSMutableURLRequest *mutRequest = [blockRequest mutableCopy];
            mutRequest.allHTTPHeaderFields = [httpHeaders copy];
            blockRequest = [mutRequest copy];
            completion(blockRequest);
        }];
    }
    else {
        completion(preRequest);
    }
}
```