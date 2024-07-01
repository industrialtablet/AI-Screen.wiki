##  HYY 3568 Series Device
Logo replacement steps:
1. Convert the new logo image format to. bmp format, and prepare two logo images to be renamed as logo. bmp and logo kernel. bmp.
2. Copy two new. bmp format logos to the device root directory (storage/mutated/0/) through the file manager, and delete the default logo.
3. Click Settings ->Display ->Replace startup logo

logo替换步骤:
1. logo需要两张bmp格式图片，分别为 logo.bmp 和 logo_kernel.bmp (其余格式图片均要转为bmp格式)
2. 将bmp格式的logo通过文件管理器复制到设备根目录下（storage/emulated/0/）
3. 点击 设置-->显示-->替换开机Logo

Demo Video
[https://www.youtube.com/watch?v=LBwPGcezCFQ](https://www.youtube.com/watch?v=LBwPGcezCFQ)



   <img src="https://github.com/industrialtablet/AI-Screen/blob/main/Documents/wiki/img-replace-logo/3568-1.jpg" width="450" height="auto"/><br/>
<p>Logo storage directory</p>


   <img src="https://github.com/industrialtablet/AI-Screen/blob/main/Documents/wiki/img-replace-logo/3568-2.jpg" width="450" height="auto"/><br/>
<p>Set to change logo</p>


***



##  HYY 3566 Series Device
Logo replacement steps: (For the method of making the logo file of lbootanimation.zip, please contact us)
1. Put the boot animation file [bootanimation.zip] and the replacement logo switch file [yf_replace_logo.xml] in the root directory of the USB flash drive
2. After booting up, enter the desktop and insert the USB flash drive to automatically update the logo
3. When you see the boot animation update completed on the screen, it will take effect the next time you boot up

logo替换步骤：（lbootanimation.zip的logo文件制作方式可联系我们）
1. U盘根目录放入开机动画文件【bootanimation.zip】和替换logo开关文件【yf_replace_logo.xml】
2. 开机后，进入桌面插入U盘会自动更新logo
3. 看到屏幕上开机动画更新完成即可。下次开机生效
