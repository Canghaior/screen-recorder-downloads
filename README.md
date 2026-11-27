# 屏幕录制器

录制 Windows 屏幕和电脑播放的声音，也可以同时录制麦克风。录完生成可回看的 MP4，开启的音源还会各自保存为 WAV。

**[下载 Windows x64 版 ZIP](https://github.com/Canghaior/screen-recorder-downloads/releases/download/v0.5.0/ScreenRecorder-0.5.0-win-x64.zip)**

## 打开软件

1. 完整解压 ZIP 到自己有写入权限的文件夹。
2. 双击 `StartScreenRecorder.exe`。首次启动需要联网，会从 Gyan 下载约 109 MiB 的 FFmpeg 组件并进行 SHA-256 校验。
3. 组件准备好后，录制窗口会自动打开。以后仍可双击同一个启动程序。

## 录制和回看

1. 在「屏幕目标」选择要录的显示器。想录指定窗口时，点「系统选择器」选取。
2. 勾选「播放声音」，并选电脑实际使用的耳机或扬声器。需要录自己说话时，再选「麦克风」。可以点「录前试音」检查电平。
3. 「保存位置」旁的「浏览」可以更改目录。默认保存在解压目录下的 `data\recordings`，每次录制生成一个子文件夹。
4. 点「开始录制」。录制中可点「收起窗口」，或者按默认快捷键 `Ctrl + Alt + Shift + H` 收起和恢复控制窗口。
5. 点「停止并保存」，等到显示「已保存」再点「回看视频」。`review.mp4` 是完整录像，`mic.wav` 和 `system.wav` 是启用后保存的独立音轨。

## 版本与组件

当前为 0.5.0，对应应用版本 0.5.0.0。本机录制与回看测试使用 Windows 11 x64。更多设备组合需实际试用。

应用目录随附 .NET 与相应第三方组件的许可说明。首次启动使用 Gyan 发布的 FFmpeg 9.0.2 Essentials。 [FFmpeg 构建发布方](https://www.gyan.dev/ffmpeg/builds/)
