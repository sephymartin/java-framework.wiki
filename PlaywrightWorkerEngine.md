### how to use PlaywrightWorkerEngine

1. declear PlaywrightWorkerEngine
```java
@EnableConfigurationProperties(PlaywrightProperties.class)
@Configuration(proxyBeanMethods = false)
public class PlaywrightConfig {

    @Bean
    public PlaywrightWorkerEngine playwrightPoolEngine(PlaywrightProperties playwrightProperties) {
        return new PlaywrightWorkerEngine(playwrightProperties);
    }
}
```

2. use PlaywrightWorkerEngine
```java
playwrightWorkerEngine.doWithPlaywright((page, browserContext) -> {
    List<CommonCookie> cookies = request.getCookies();
    if (!CollectionUtils.isEmpty(cookies)) {
        List<Cookie> list = new ArrayList<>(cookies.size());
        for (CommonCookie cookie : cookies) {
            Cookie c = new Cookie(cookie.getName(), cookie.getValue());
            c.setDomain(cookie.getDomain());
            c.setPath(cookie.getPath());

            c.setExpires((cookie.getExpireTime().getTime() / 1000D));
            c.setHttpOnly(cookie.getSecure());
            c.setSecure(cookie.getSecure());
            list.add(c);
        }
        browserContext.addCookies(list);
    }

    PlaywrightUtils.pageRouteSettings(page);
    if (request.getHeaders() != null) {
        page.setExtraHTTPHeaders(request.getHeaders());
    }
    log.info("request url: {}", request.getUrl());
    page.navigate(request.getUrl());

    try {
        if (StringUtils.isNoneBlank(request.getValidateSelector())) {
            ElementHandle elementHandle =
                PlaywrightUtils.querySelector(page, request.getValidateSelector(), 10, false);
            if (elementHandle == null) {
                return null;
            }
        }
        TextResource resource = new TextResource();
        resource.setContent(page.content());
        resource.setMimeType(null);
        return resource;
    } finally {
        List<Cookie> list = browserContext.cookies();
        if (!CollectionUtils.isEmpty(list)) {
            List<CommonCookie> cookieList = new ArrayList<>(list.size());
            for (Cookie cookie : list) {
                CommonCookie c = new CommonCookie();
                c.setName(cookie.name);
                c.setValue(cookie.value);
                c.setDomain(cookie.domain);
                c.setPath(cookie.path);
                c.setExpireTime(new Date((long)(cookie.expires * 1000)));
                c.setSecure(cookie.secure);
                cookieList.add(c);
            }
            request.setCookies(cookieList);
        }
    }
});
```

3. properties config example
```yaml
playwright:
  screenshotDir: '/screenshot'

  # 浏览器类型 chromium, firefox, webkit
  browderType: 'firefox'
  # 初始化js脚本

  screenSizeSettings:
    # 屏幕宽度
    width: 1920
    # 屏幕高度
    height: 1080

  viewportSizeSettings:
    # 视口宽度
    width: 1920
    # 视口高度
    height: 1080

  pageSettings:
    # 默认超时时间
    defaultTimeout: 60000

  launchOptions:
    # 是否启用无头模式
    headless: true
    # 每次操作延迟时间，以便观察，单位毫秒，
    slowMo: 100
    args:
      - -–no-first-run # 跳过第一次运行任务
      - --disable-gpu
      - --single-process # Dom解析和渲染放到同一进程
      - --no-zygote # 禁止使用合子进程来分叉子进程
      - -–disable-dev-shm-usage # 禁止使用 /dev/shm 共享内存
      - --no-sandbox # 禁止沙箱
      - -–disable-setuid-sandbox # Disable the setuid sandbox (Linux only)
      -
    firefoxUserPrefs:
      'media.autoplay.default': 5 # 0:allow; 1:blockAudible; 5:blockAll
      'media.autoplay.allow-extension-background-pages': false
      'media.autoplay.block-event.enabled': true
      'media.autoplay.blocking_policy': 1

  contextOptions:
    # 设置浏览器语言
    locale: 'zh-CN'
    # 时区
    timezoneId: 'Asia/Shanghai'
    #    userAgent: 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36 Edg/97.0.1072.69'
    userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/100.0.4896.127 Safari/537.36 Edg/100.0.1185.50'
```