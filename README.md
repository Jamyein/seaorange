# hexo-theme-seaorange


---

<center><img src="./source/img/seaorange-preview.png"></center>

支持版本
--------
```
Hexo:7.2.0^
```

有什么
--------

1. 可选开启 waline 评论
2. 适配深色模式
3. 适配移动端
4. 极简风格
5. 单一MD色彩


Install
-------

```
$ git clone https://github.com/Jamyein/seaorange.git themes/seaorange
```

```
$ git subtitle add https://github.com/Jamyein/seaorange.git themes/seaorange
```


Enable
------

Modify theme setting in _config.yml to seaorange

```
...
theme: seaorange
...
```


Create Page
-----------

```
$ hexo new page about
```

Update
------

```
cd themes/seaorange
git pull
```

Configuration
-------------

```
# main menu navigation

site:
  avatar: /img/avator.avif # head portrait.

homelink: /index.html

link:
  enable: true # true to enable the social media link, show you link to it.
  rss: /rss.xml
  github: https://github.com/Jamyein
  about: /about/index.html

favicon: /img/favicon.ico # you can change to you ico

waline: 
  enable: false # true to enable the waline
  serverURL: https://waline-1-z7968183.deta.app/ # your comment server url

since: 2023

```

Licence
-------

MIT
