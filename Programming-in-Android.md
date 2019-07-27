Below features are supported for Android.
* Most daily used APIs: [Pair](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Pair_view.html), [Triple](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Triple_view.html), [Tuple](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Tuple_view.html), [Multiset](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Multiset_view.html), [BiMap](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/BiMap_view.html), [Multimap](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Multimap_view.html), [ImmutableList](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/ImmutableList_view.html), [ImmutableSet](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/ImmutableSet_view.html), [ImmutableMap](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/ImmutableMap_view.html), [Splitter](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Splitter_view.html), [Joiner](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Joiner_view.html), [Builder](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Builder_view.html), [Difference](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Difference_view.html), [IOUtil](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/IOUtil_view.html), [N](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/N_view.html) ...

* A JSON Parser: Easy to learn, simple to use, two times faster than Gson and more powerful.

* The simplest synchronous/asynchronous HTTP client: [HttpClient](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/HttpClient_view.html) and OKHttpClient

* Agile Restful Web service development: HttpProxy, which is similar with Retrofit and even simpler.

* Most convenient utility for SQLite: [SQLiteExecutor](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/SQLiteExecutor_view.html) and [SQLBuilder](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/SQLBuilder_view.html). No configuration/Annotation

* [Stream](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Stream_view.html) + [AsyncExecutor](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Async_Android_view.html) + [CompletableFuture](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/CompletableFuture_Android_view.html) + [Futures](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Futures_Android_view.html) with Lambdas supported by [Retrolambda](https://github.com/evant/gradle-retrolambda) -> [RxJava](https://github.com/ReactiveX/RxJava)

* [EventBus](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/EventBus_view.html) and [Fu](https://cdn.staticaly.com/gh/landawn/abacus-util/master/docs/Fu_view.html). More at: Java API docs

The coming version Android studio is going to support Java 8 features. The Stream API provided in abacus-util mostly is consistent with the Stream API in JDK 8. It's very easy to replace with each other. The implementation of Stream API in abacus-util is pretty straight forward. In a lot of scenarios, it's even faster than the implementation in JDK 8. Besides int, long, double, other primitive types: boolean, char, byte, short, float are also supported by the Stream API in abacus-util. Additionally, a lot of methods(e.g. forEach, filter...) in N are also designed to support functional programming...Enjoying 
Note: I tested on Android Studio 2.1 RC. and found couple of issues: 1), Instant run is not supported. 2), slow, 3), unable to show the variable value in debug. So maybe it's better to stay with Retrolambda before new Java 8 features become stable.

* Switch smoothly between UI and background threads by the fluent execute/callback APIs in CompletableFuture

```java
TPExecutor.execute(() -> {
    return accountService.createAccount(signUpRequest);
}).thenRunOnUI((signUpResp, signUpError) -> {
    signInButton.setText("SIGN UP");
    ProgressBarTask.finish();

    if (Fu.check(signUpResp)) {
        final LoginRequest signInRequest = new LoginRequest().setAccessToken(accessToken).setLoginId(signUpRequest.getEmailAddress())
            .setLoginPassword(signUpRequest.getPassword());

        TPExecutor.execute(() -> {
            return accountService.login(signInRequest);
        }).thenRunOnUI((signInResp, signInError) -> {
            if (Fu.check(signInResp)) {
                final Account account = signInResp.getAccount();
                Settings.setUserId(account.getId());
                Settings.setUserName(account.getFullName());
                Settings.setRWSUserAccessToken(signInResp.getUserAccessToken());

                final Intent intent = new Intent();
                intent.putExtra(Fu.USER_ACCESS_TOKEN, signInResp.getUserAccessToken());
                setResult(RESULT_OK, intent);
            } else {
                startActivity(new Intent(this, SignInActivity.class));
            }

            finish();
        });
    } else {
        if (signUpResp != null) {
            if (signUpResp.getRespCode() == ResponseCode.LOGIN_ID_NOT_AVAILABLE) {
                Fu.showToast("Email address: " + email + " has been used. Please try with another one or go to sign in page to login " +
                    "directly");
            } else {
                Fu.showToast("Unable to create account due to", signUpResp);
            }
        } else {
            Fu.showToast("Unable to create account due to network or system error.");
        }
    }
});
```