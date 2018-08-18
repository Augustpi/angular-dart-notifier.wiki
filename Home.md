## Welcome to the angular-dart-notifier wiki!

![Angular dart Notifier](https://woorklab.com/images/notifier.png)



* First step import notifier.dart file in the **lib/src/** directory

```
  void sendNotifier(String type, String title, String content, int duration){
    Notifier(type, title, content, duration).show();
 }
```


```
Notifier(type, title, content, duration).show();
```

![Angular dart notifier example](https://woorklab.com/images/notifier2.png)