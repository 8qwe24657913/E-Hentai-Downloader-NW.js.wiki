# XP用户请注意，当前nw.js版本不支持windows XP
### XP系统已被淘汰，请升级操作系统
若非要使用，可使用nw.js v0.12.3 [度盘](http://pan.baidu.com/s/1dEoDQKD#4k7s)（密码: 4k7s）与[master分支下的package.nw](https://github.com/8qwe24657913/E-Hentai-Downloader-NW.js/raw/master/package.nw)，出现问题概不负责

# 关于下载
1. 首先下载nw.js并解压

    - [官方](http://nwjs.io/downloads/)下载

    - 考虑到天朝用户难以从官网下载，提供一份[度盘](https://pan.baidu.com/s/1c2ALczQ#iiyr)（密码: iiyr）下载，只有win的，32位系统请下载ia32，64位系统请下载x64，带-remove-nacl的是我阉割了Native Client相关组件以减小大小，需要自取

    - 提供的度盘下载为SDK版本，因为SDK版本有Devtools，方便用户截图报告错误，没有这个需求的话官网的normal版本一样可以用

2. 然后下载[package.nw](https://github.com/8qwe24657913/E-Hentai-Downloader-NW.js/raw/v0.13%2B/package.nw)

3. 把**解压后的**`package.nw`**文件夹**放在与exe同目录下，打开exe即可运行
> **注意:** 和[这个issue](https://github.com/8qwe24657913/E-Hentai-Downloader-NW.js/issues/1)里说的一样
> * 如果你只把`package.nw`这个**文件**放进去, 图片会被下载到你的临时文件夹里
> * 如果你把它解压(你可以把它改名为package.nw.zip)到一个名为`package.nw`的**文件夹**里, 图片会被保存到这个叫`package.nw`的文件夹里
4. 什么你是Linux/Mac用户？这点事都不会自己查，基本也就告别自行车了

    停停停大爷别打我>_< Linux和nw.js二进制文件放一起，Mac放在nwjs.app/Contents/Resources/下


# 关于墙
- 把url里的g.换成r.有惊喜
- ehd-nw会使用系统代理，包括PAC，但HTTPS/SOCKS代理暂未支持
- 最近风声紧，梯子且用且珍惜


# 关于Cookies
- 进eh，按F12打开console
- 输入`copy(document.cookie)`并回车
- 把cookies粘贴到ehd的对应框里，别忘了点Save


# 关于使用方法
- 把你中意的gallery的地址贴到URL框里，点击"Download Archive"即可