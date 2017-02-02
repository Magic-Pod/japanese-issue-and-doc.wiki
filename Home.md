# Magic Pod 各種情報

### iOS10.2 + シミュレータのCapabilitiesサンプル

```javascript
{   
    "automationName": "XCUITest",  
    "platformName": "iOS",  
    "platformVersion": "10.2",  
    "deviceName": "iPhone 7 Plus", 
    "app": "アプリのフルパス" 
}
```

### AndroidのCapabilitiesサンプル

```javascript
{  
    "platformName": "Android",  
    "deviceName": "Android",  
    "appPackage":"…..",  
    "appActivity": "…"
}
```

- appPackageとappActivityを知るには、アプリを開いた状態で `adb shell dumpsys activity` し、スタックトレースを見ていく。

### テスト実行用package.json

https://drive.google.com/file/d/0Bw8Cp5dU8i3maXROTEcxX1lMWjg/view?usp=sharing

### スライド

https://drive.google.com/file/d/0Bw8Cp5dU8i3mQldSTTRqb3c1ZXM/view?usp=sharing

### Magic Pod Desktopのコマンドライン実行

`Magic-Pod-Desktop.app/Contents/MacOS/command.sh run`

# ハンズオン事後アンケートURL

https://docs.google.com/forms/d/e/1FAIpQLSe0Uy76mz_wFygkpPXfc22KCAk7a_Q2GJUIcypyqXD7jLniqA/viewform