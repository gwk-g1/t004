小小放映室 V4.0

本版本以用户上传的 voice_control_v2(1).html 中的 Web Speech API 识别生命周期为基础：
- zh-CN / continuous=true / interimResults=true / maxAlternatives=1
- V2 的麦克风 getUserMedia 音频约束
- V2 的 AudioContext / Analyser 音量分析方式
- V2 的 onresult 临时/最终结果处理方式
- V2 的 onerror 权限错误处理方式
- V2 的 onend 350ms 自动重启方式

V3 视觉布局保留：黑夜遮罩、左侧角色、右侧电视、语音开关灯、视频播放。
识别结果会在浏览器 F12 -> Console 中打印。

目录：
  index.html
  assets/
    character-front.webp
    character-angle.webp
    character-side.webp
    character-back.webp
    character-front2.webp
    video.mp4   <- 请放入你的视频
    reply.mp3   <- 请放入开灯回复音频

运行：VS Code Live Server / localhost / HTTPS。
首次访问需要在浏览器弹窗中允许麦克风。网页随后自动监听。
命令：开灯、关灯、播放视频、暂停视频。
