# Android Development
## AndroidStudio
### Issue - Device supports x86_64, but APK only supports Ameabi
**统计一下查到的关于这个问题的解决方法**
1. 检查`Build.Gradle`，搜索`abiFilters`，指定要兼容的架构
2. 检查手机的Developer Option，查看USBDebug是否打开
3. 检查AndroidStudio中Build选项中的BuildVariants，部分情况下在其出现的选项中可以选择所需要的架构
4. 对于使用Genymotion中的AVD的人来说，可以尝试下载Genymotion-ARM-Translation_v1.1.zip，直接将zip压缩文件丢进打开后的AVD中，在弹出的对话框里点击OK，如果成功，重启即可