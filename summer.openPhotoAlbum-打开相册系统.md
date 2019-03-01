
# summer.openPhotoAlbum [打开相册系统](https://moli.yonyoucloud.com/molidoc/docs/summer/23)

### 示例代码1
> 场景： 选取**单张图片**

* JS代码
```
summer.openPhotoAlbum({
    compressionRatio:'0.6', // 按比例压缩图片大小，值为0-1，例如：”compressionRatio” : 0.5；注：type为multiple时不支持此参数
    callback : function (args){
        var resStr = JSON.stringify(args);
        console.log(resStr);
    }
});
```
*  返回值-控制台输出：
```
 {
 "_status" : "success",
 "compressImgPath" : "/storage/emulated/0/Android/data/com.yonyou.summer.preview/files/mmexport1544066351818.jpg",
 "compressionRatio" : "0.5",
 "imgPath" : "/storage/emulated/0/tencent/MicroMsg/WeiXin/mmexport1544066351818.jpg"
}
```

### 示例代码2
> 场景： 选取**多张图片**

* JS代码
```
summer.openPhotoAlbum({
    compressionRatio:'0.6', // 按比例压缩图片大小，值为0-1，例如：”compressionRatio” : 0.5；注：type为multiple时不支持此参数
    callback : function (args){
        var resStr = JSON.stringify(args);
        console.log(resStr);
    }
});
```
*  返回值-控制台输出：
```
 {
    "imgPaths":[{"imgPath":"/storage/emulated/0/DCIM/Camera/IMG_20181211_180523R.jpg"}, 
                {"imgPath":"/storage/emulated/0/DCIM/Camera/IMG_20181211_171538R.jpg"}]
}
```