# Viewport
默认设置：
><meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no"/>

----------------------------------
width //可视宽度
>设定值：
- pixel_value
- device-width //设备宽

height //可视高度
>设定值：
- pixel_value
- device-height //设备宽

user-scalable //缩放功能
>设定值：
- 0.01–10 //允许缩放范围 
- 1, yes, or true //允许缩放
- 0, no, or false //不许缩放
-- 关于user-scalable在安卓上无效的问题

initial-scale  //初始缩放比例  
minimum-scale  //最小缩放比例  
maximum-scale  //最大缩放比例  
>设定值：
- float_value（ 0.0 - 10.0 ）
- 1 //按照width真实宽度显示

target-densitydpi //屏幕像素密度（!2014年已不推荐使用）
>设定值：
- device-dpi //使用设备dpi不缩放
- high-dpi //使用高dpi，其他像素密度设备显示缩小。
- medium-dpi(default) //使用中等dpi，高像素密度设备显示放大， 低像素密度设备显示缩小。
- low-dpi -使用低dpi。中等像素密度和高像素密度设备显示放大。
- float_value（ 70 - 400 ）
