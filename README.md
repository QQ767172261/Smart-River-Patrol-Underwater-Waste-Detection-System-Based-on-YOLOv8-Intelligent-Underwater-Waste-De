智慧河道巡检-基于YOLOv8的水下垃圾检测系统，

包括
全部源码
完整标注的数据集
训练好的模型及训练结果
项目运行教程

内含7000张水下垃圾数据集
包含['bio', 'plastic', 'rov', 'timestamp', 'unknown', 'metal', 'wood', 'rubber', 'cloth', 'fishing', 'paper', 'papper']，12类![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/fa6b651583534334a3b794034a21702d.png)


本项目已经训练好模型，配置成功环境可直接使用，运行效果见介绍图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6eed38dcb5b144958ef6e836fbc013cd.png)

项目介绍：
软件：Pycharm+Anaconda（或者VSCode+Anaconda）
环境：python3.9 opencv-python PyQt5 ultralytics torch1.9等
文件：
①完整程序文件（.py等）
②UI界面源文件、图标（.ui、.qrc、.py等）
③数据集图片，项目运行教程（.jpg、.txt等）
功能：支持图片、视频及摄像头进行检测；支持选择模型；界面可实时显示目标位置、目标总数、置信度等信息；支持批量检测在界面直接查看所有检测结果；支持检测结果保存。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2f16a7097a6e4d0d9c84d9e69c1ab9c6.png)

①选择单张图片或者图片文件夹进行识别
②选择视频文件进行识别
③调用本地摄像头进行识别
④自定义置信度，IOU阈值
⑤选择显示标签和原图
⑥选择检测模型
⑦查看批量检测每一张检测结果

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/20571d5b3dbe421385e9a492107e44fc.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0224b51a8fc54d54aab73f204bf31202.png)

---

# 🌊 基于 YOLOv8 的水下垃圾智能检测系统 —— 海洋环保与ROV巡检专用平台

## 一、项目概览表

| 项目维度       | 内容描述                                                                 |
|----------------|--------------------------------------------------------------------------|
| **项目名称**   | 基于YOLOv8的水下垃圾检测系统                                             |
| **核心算法**   | YOLOv8 (Ultralytics)                                                     |
| **检测类别**   | **12类**：`bio`, `plastic`, `rov`, `timestamp`, `unknown`, `metal`, `wood`, `rubber`, `cloth`, `fishing`, `paper`, `papper` |
| **数据集规模** | 7000张高质量水下场景标注图片                                             |
| **输入支持**   | 单张图片 / 图片文件夹(批量) / 视频文件 / 实时摄像头                      |
| **输出形式**   | 可视化标注界面 + 实时统计面板 + 结果保存 (图片/文本/报告)                |
| **前端框架**   | PyQt5 (桌面GUI，支持拖拽、实时预览、多线程)                              |
| **深度学习**   | PyTorch 1.9+ + Ultralytics YOLOv8                                        |
| **图像处理**   | OpenCV-python                                                            |
| **开发环境**   | PyCharm / VSCode + Anaconda (Python 3.9)                                 |
| **适用场景**   | 海洋清理、ROV遥控作业、水下机器人视觉、环保监测、毕业设计、AI竞赛        |

---

## 二、系统功能矩阵表

| 功能模块         | 子功能                     | 描述                                                                 |
|------------------|----------------------------|----------------------------------------------------------------------|
| **图像检测**     | 单图识别                   | 选择单张水下图片，实时显示12类垃圾位置、数量、置信度                 |
|                  | 批量检测                   | 选择文件夹，自动遍历所有图片，列表展示每张结果，支持导出汇总报告     |
| **视频检测**     | 文件播放                   | 加载ROV或潜水员拍摄视频，逐帧检测，实时显示进度与各类垃圾密度        |
|                  | 摄像头实时                 | 调用本地摄像头或USB工业相机，毫秒级响应，适合水下设备部署            |
| **参数配置**     | 阈值调节                   | 滑动条自定义 **置信度 (Conf)** 和 **IOU阈值**，适应浑浊水体          |
|                  | 显示选项                   | 勾选“显示标签”、“显示原图对比”                                     |
| **模型管理**     | 模型切换                   | 下拉菜单选择不同的 `.pt` 权重文件 (如 `underwater_best.pt`)          |
| **结果展示**     | 实时统计                   | 界面右侧实时显示：垃圾总数、各类别分布 (如：塑料x3, 金属x1)          |
|                  | 详情查看                   | 批量检测时，点击列表项可查看单张大图及详细数据                       |
| **数据导出**     | 结果保存                   | 保存标注后的图片、检测结果文本文件 (JSON/TXT/CSV)，支持生成PDF报告   |

---

## 三、技术架构蓝图表

| 层级           | 技术组件                  | 作用说明                                                                 |
|----------------|---------------------------|--------------------------------------------------------------------------|
| **表现层 (UI)**| PyQt5                     | 构建桌面图形界面，包含菜单栏、工具栏、绘图区、控制区、状态栏           |
|                | QThread                   | 多线程处理视频/摄像头流，防止界面卡顿                                  |
| **业务逻辑层** | Python Controller         | 响应用户操作，调度检测任务，更新UI数据，计算垃圾密度指标               |
| **AI引擎层**   | YOLOv8 (Ultralytics)      | 核心检测引擎，加载12类水下垃圾专用权重，执行推理                       |
|                | PyTorch                   | 深度学习后端，支持CPU/GPU加速                                          |
| **数据处理层** | OpenCV                    | 图像读取、预处理、视频帧提取、色彩增强 (可选扩展)                      |
| **存储层**     | 文件系统                  | 存储原始数据、模型权重、检测结果图片                                   |
|                | JSON/CSV                  | 结构化存储检测坐标、类别、置信度、时间戳                               |

---

## 四、12类水下垃圾类别详解表

| 类别ID | 英文名称   | 中文名称       | 描述                                     | 环保优先级 |
|--------|------------|----------------|------------------------------------------|----------|
| 0      | bio        | 生物残骸       | 海藻、贝壳、鱼骨等自然有机物             | 低       |
| 1      | plastic    | 塑料制品       | 瓶子、袋子、包装等人工合成材料           | **高**   |
| 2      | rov        | ROV设备        | 遥控潜水器自身部件（用于自识别）         | -        |
| 3      | timestamp  | 时间戳水印     | 视频中的时间标记（用于过滤或定位）       | -        |
| 4      | unknown    | 未知物体       | 无法明确分类的异物                       | 中       |
| 5      | metal      | 金属制品       | 罐头、螺丝、钢筋等                       | 中高     |
| 6      | wood       | 木质垃圾       | 木板、树枝、家具碎片                     | 中       |
| 7      | rubber     | 橡胶制品       | 轮胎、手套、密封圈等                     | 中       |
| 8      | cloth      | 织物垃圾       | 衣物、绳索、渔网布料                     | 中高     |
| 9      | fishing    | 渔业用品       | 鱼钩、浮标、破损渔具                     | **高**   |
| 10     | paper      | 纸类垃圾       | 纸张、 cardboard、包装盒                 | 中       |
| 11     | papper     | 纸类垃圾(拼写变体)| 同上，可能是标注误差或不同来源           | 中       |

> 💡 **数据价值**：该数据集覆盖了海底常见的人造垃圾类型，特别针对海洋污染热点区域设计，能辅助自动化清理机器人精准抓取高危污染物（如塑料、渔具）。

---

## 五、最简易完整代码实现 (PyQt5 + YOLOv8 单文件版)

> 💡 **说明**：这是一个精简但功能完整的单文件示例，实现了**图片检测、摄像头实时检测、阈值调节、结果显示、批量处理**。你可以直接保存为 `main.py` 运行。

```python
import sys
import os
from PyQt5.QtWidgets import QApplication, QMainWindow, QPushButton, QLabel, QVBoxLayout, QHBoxLayout, QWidget, QFileDialog, QSlider, QGroupBox, QComboBox, QTextEdit, QListWidget, QListWidgetItem
from PyQt5.QtCore import Qt, QTimer, QThread, pyqtSignal
from PyQt5.QtGui import QImage, QPixmap, QFont
from ultralytics import YOLO
import cv2
import numpy as np
import datetime

class DetectionThread(QThread):
    frame_signal = pyqtSignal(QImage, dict, int) # 图像，统计，总帧数

    def __init__(self, model, conf=0.25):
        super().__init__()
        self.model = model
        self.conf = conf
        self.running = False
        self.cap = None
        self.frame_count = 0

    def run(self):
        self.running = True
        self.frame_count = 0
        while self.running and self.cap:
            ret, frame = self.cap.read()
            if not ret:
                break
            
            self.frame_count += 1
            # 执行检测
            results = self.model.predict(frame, conf=self.conf, verbose=False)
            result = results[0]
            
            # 绘制结果
            annotated_frame = result.plot()
            
            # 统计信息
            stats = {}
            if result.boxes is not None:
                for cls_id in result.boxes.cls:
                    name = self.model.names[int(cls_id)]
                    stats[name] = stats.get(name, 0) + 1
            
            # 转换格式供QT显示 (BGR -> RGB)
            rgb_image = cv2.cvtColor(annotated_frame, cv2.COLOR_BGR2RGB)
            h, w, ch = rgb_image.shape
            bytes_per_line = ch * w
            q_image = QImage(rgb_image.data, w, h, bytes_per_line, QImage.Format_RGB888)
            
            self.frame_signal.emit(q_image, stats, self.frame_count)
        
        self.stop_camera()

    def start_camera(self, source=0):
        self.cap = cv2.VideoCapture(source)
        if not self.cap.isOpened():
            print("无法打开摄像头")
            return
        self.start()

    def stop_camera(self):
        self.running = False
        if self.cap:
            self.cap.release()
        self.wait()

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("🌊 水下垃圾检测系统 (YOLOv8)")
        self.setGeometry(100, 100, 1400, 900)
        
        # 加载模型
        self.model = None
        self.load_default_model()

        self.thread = None
        self.current_stats = {}
        self.batch_results = [] # 存储批量检测结果

        self.init_ui()

    def load_default_model(self):
        try:
            # 优先尝试加载用户训练好的水下垃圾模型
            if os.path.exists('best.pt'):
                self.model = YOLO('best.pt')
                print("✅ 已加载自定义模型 best.pt")
            elif os.path.exists('underwater_garbage.pt'):
                self.model = YOLO('underwater_garbage.pt')
                print("✅ 已加载 underwater_garbage.pt")
            else:
                # 如果没有专用模型，加载默认模型作为演示（效果可能不佳）
                self.model = YOLO('yolov8n.pt')
                print("⚠️ 未找到专用模型，已加载默认 yolov8n.pt (请替换为水下垃圾训练模型)")
        except Exception as e:
            print(f"模型加载失败: {e}")
            self.model = None

    def init_ui(self):
        central_widget = QWidget()
        self.setCentralWidget(central_widget)
        main_layout = QHBoxLayout(central_widget)

        # --- 左侧：控制与统计面板 ---
        left_panel = QVBoxLayout()
        left_panel.setAlignment(Qt.AlignTop)
        
        # 1. 模型管理
        model_group = QGroupBox("🤖 模型管理")
        model_layout = QVBoxLayout()
        self.model_combo = QComboBox()
        self.model_combo.addItems(["best.pt", "underwater_garbage.pt", "yolov8n.pt", "yolov8s.pt"])
        self.model_combo.currentTextChanged.connect(self.change_model)
        model_layout.addWidget(self.model_combo)
        
        self.btn_reload = QPushButton("重新加载模型")
        self.btn_reload.clicked.connect(self.reload_model)
        model_layout.addWidget(self.btn_reload)
        
        model_group.setLayout(model_layout)
        left_panel.addWidget(model_group)

        # 2. 参数设置
        param_group = QGroupBox("⚙️ 检测参数")
        param_layout = QVBoxLayout()
        
        # 置信度
        self.conf_label = QLabel(f"置信度阈值: 0.25")
        self.conf_slider = QSlider(Qt.Horizontal)
        self.conf_slider.setMinimum(10)
        self.conf_slider.setMaximum(90)
        self.conf_slider.setValue(25)
        self.conf_slider.valueChanged.connect(lambda v: self.conf_label.setText(f"置信度阈值: {v/100:.2f}"))
        param_layout.addWidget(self.conf_label)
        param_layout.addWidget(self.conf_slider)
        
        # IOU
        self.iou_label = QLabel(f"IOU 阈值: 0.45")
        param_layout.addWidget(self.iou_label)
        
        param_group.setLayout(param_layout)
        left_panel.addWidget(param_group)

        # 3. 操作按钮
        btn_group = QGroupBox("🚀 检测模式")
        btn_layout = QVBoxLayout()
        
        self.btn_img = QPushButton("📷 单张图片检测")
        self.btn_img.clicked.connect(self.detect_image)
        btn_layout.addWidget(self.btn_img)
        
        self.btn_batch = QPushButton("📂 批量图片检测")
        self.btn_batch.clicked.connect(self.detect_batch)
        btn_layout.addWidget(self.btn_batch)
        
        self.btn_cam = QPushButton("🎥 开启摄像头")
        self.btn_cam.clicked.connect(self.toggle_camera)
        btn_layout.addWidget(self.btn_cam)
        
        self.btn_video = QPushButton("🎬 选择视频检测")
        self.btn_video.clicked.connect(self.detect_video)
        btn_layout.addWidget(self.btn_video)
        
        btn_group.setLayout(btn_layout)
        left_panel.addWidget(btn_group)

        # 4. 统计信息
        stat_group = QGroupBox("📊 实时统计")
        stat_layout = QVBoxLayout()
        self.stat_text = QTextEdit()
        self.stat_text.setReadOnly(True)
        self.stat_text.setFont(QFont("Consolas", 10))
        self.stat_text.setMaximumHeight(250)
        stat_layout.addWidget(self.stat_text)
        stat_group.setLayout(stat_layout)
        left_panel.addWidget(stat_group)
        
        # 5. 批量结果列表
        batch_group = QGroupBox("📋 批量检测记录")
        batch_layout = QVBoxLayout()
        self.batch_list = QListWidget()
        self.batch_list.itemClicked.connect(self.show_batch_item)
        batch_layout.addWidget(self.batch_list)
        batch_group.setLayout(batch_layout)
        left_panel.addWidget(batch_group)

        left_panel.addStretch()
        main_layout.addLayout(left_panel, 1)

        # --- 右侧：结果显示区域 ---
        right_panel = QVBoxLayout()
        
        self.image_label = QLabel("请点击按钮开始检测\n支持图片/视频/摄像头\n检测类别：塑料/金属/木材/橡胶/织物/渔具/纸张等12类")
        self.image_label.setAlignment(Qt.AlignCenter)
        self.image_label.setStyleSheet("QLabel { background-color: #f5f5f5; border: 2px dashed #aaa; color: #666; font-size: 16px; }")
        self.image_label.setMinimumSize(800, 600)
        
        right_panel.addWidget(self.image_label)
        
        # 底部状态栏
        self.status_label = QLabel("就绪")
        self.status_label.setStyleSheet("color: gray; padding: 5px;")
        right_panel.addWidget(self.status_label)
        
        main_layout.addLayout(right_panel, 3)

    def reload_model(self):
        model_name = self.model_combo.currentText()
        if os.path.exists(model_name):
            self.model = YOLO(model_name)
            self.status_label.setText(f"✅ 模型已重新加载: {model_name}")
        else:
            self.status_label.setText(f"❌ 未找到模型文件: {model_name}")

    def change_model(self, model_name):
        pass 

    def detect_image(self):
        if not self.model:
            self.status_label.setText("❌ 请先加载模型")
            return
        file_path, _ = QFileDialog.getOpenFileName(self, "选择图片", "", "Images (*.jpg *.png *.bmp)")
        if file_path:
            self.status_label.setText(f"正在处理: {os.path.basename(file_path)}...")
            img = cv2.imread(file_path)
            if img is None:
                return
            
            conf = self.conf_slider.value() / 100.0
            results = self.model.predict(img, conf=conf, verbose=False)
            result = results[0]
            
            annotated_img = result.plot()
            self.show_image(annotated_img)
            
            # 更新统计
            self.update_stats(result)
            self.status_label.setText(f"✅ 检测完成: {os.path.basename(file_path)}")

    def detect_batch(self):
        if not self.model:
            return
        folder_path = QFileDialog.getExistingDirectory(self, "选择图片文件夹")
        if not folder_path:
            return
        
        self.batch_list.clear()
        self.batch_results = []
        self.status_label.setText("🔄 开始批量检测...")
        
        files = [f for f in os.listdir(folder_path) if f.lower().endswith(('.jpg', '.png', '.bmp'))]
        conf = self.conf_slider.value() / 100.0
        
        for i, filename in enumerate(files):
            path = os.path.join(folder_path, filename)
            img = cv2.imread(path)
            if img is None: continue
            
            results = self.model.predict(img, conf=conf, verbose=False)
            result = results[0]
            annotated_img = result.plot()
            
            # 统计
            stats = {}
            count = 0
            if result.boxes is not None:
                count = len(result.boxes)
                for cls_id in result.boxes.cls:
                    name = self.model.names[int(cls_id)]
                    stats[name] = stats.get(name, 0) + 1
            
            # 保存结果到内存
            self.batch_results.append({
                'name': filename,
                'count': count,
                'stats': stats,
                'img': annotated_img,
                'result_obj': result
            })
            
            # 添加到列表
            item_text = f"{i+1}. {filename} - 发现 {count} 件垃圾"
            if count > 0:
                # 简单显示主要问题
                main_issue = max(stats, key=stats.get)
                item_text += f" ({main_issue})"
            item = QListWidgetItem(item_text)
            self.batch_list.addItem(item)
            
            # 显示第一张作为预览
            if i == 0:
                self.show_image(annotated_img)
                self.update_stats(result)
        
        self.status_label.setText(f"✅ 批量检测完成: 共处理 {len(files)} 张图片")

    def show_batch_item(self, item):
        index = self.batch_list.row(item)
        if 0 <= index < len(self.batch_results):
            data = self.batch_results[index]
            self.show_image(data['img'])
            # 构造临时result对象用于统计显示 (简化处理)
            class MockResult:
                def __init__(self, boxes_count):
                    self.boxes = [None] * boxes_count if boxes_count > 0 else None
            # 这里为了简单，直接复用 update_stats 逻辑，实际应解析 data['stats']
            # 我们手动构建一个简化的显示
            stat_str = f"文件: {data['name']}\n"
            stat_str += f"总垃圾数: {data['count']}\n" + "-"*20 + "\n"
            for k, v in sorted(data['stats'].items()):
                stat_str += f"{k}: {v}\n"
            self.stat_text.setText(stat_str)

    def toggle_camera(self):
        if self.thread and self.thread.running:
            self.thread.stop_camera()
            self.btn_cam.setText("🎥 开启摄像头")
            self.image_label.setText("摄像头已停止")
            self.image_label.setStyleSheet("QLabel { background-color: #f5f5f5; border: 2px dashed #aaa; color: #666; font-size: 16px; }")
            self.status_label.setText("⏹ 摄像头已停止")
        else:
            if not self.model:
                self.status_label.setText("❌ 请先加载模型")
                return
            self.thread = DetectionThread(self.model, conf=self.conf_slider.value()/100.0)
            self.thread.frame_signal.connect(self.update_camera_frame)
            self.thread.start_camera(0) # 0表示默认摄像头
            self.btn_cam.setText("⏹ 停止摄像头")
            self.status_label.setText("🎥 摄像头运行中...")

    def detect_video(self):
        file_path, _ = QFileDialog.getOpenFileName(self, "选择视频", "", "Videos (*.mp4 *.avi *.mov)")
        if not file_path:
            return
        
        if self.thread and self.thread.running:
            self.thread.stop_camera()
            
        self.thread = DetectionThread(self.model, conf=self.conf_slider.value()/100.0)
        self.thread.frame_signal.connect(self.update_camera_frame)
        self.thread.cap = cv2.VideoCapture(file_path)
        if not self.thread.cap.isOpened():
            self.status_label.setText("❌ 无法打开视频文件")
            return
        self.thread.start()
        self.status_label.setText(f"🎬 视频播放中: {os.path.basename(file_path)}")

    def update_camera_frame(self, q_image, stats, frame_count):
        pixmap = QPixmap.fromImage(q_image)
        scaled_pixmap = pixmap.scaled(self.image_label.size(), Qt.KeepAspectRatio, Qt.SmoothTransformation)
        self.image_label.setPixmap(scaled_pixmap)
        self.image_label.setStyleSheet("") 
        
        # 更新统计文本
        total = sum(stats.values())
        stat_str = f"当前帧: {frame_count}\n"
        stat_str += f"总垃圾数: {total}\n" + "-"*20 + "\n"
        for k, v in sorted(stats.items()):
            stat_str += f"{k}: {v}\n"
        
        if total > 0:
            if 'plastic' in stats or 'fishing' in stats:
                stat_str += "\n⚠️ 严重警告：发现塑料或渔具！优先清理"
            else:
                stat_str += "\n⚠️ 提示：发现水下垃圾，建议关注"
                
        self.stat_text.setText(stat_str)

    def show_image(self, cv_image):
        rgb_image = cv2.cvtColor(cv_image, cv2.COLOR_BGR2RGB)
        h, w, ch = rgb_image.shape
        bytes_per_line = ch * w
        q_image = QImage(rgb_image.data, w, h, bytes_per_line, QImage.Format_RGB888)
        pixmap = QPixmap.fromImage(q_image)
        scaled_pixmap = pixmap.scaled(self.image_label.size(), Qt.KeepAspectRatio, Qt.SmoothTransformation)
        self.image_label.setPixmap(scaled_pixmap)
        self.image_label.setStyleSheet("")

    def update_stats(self, result):
        stats = {}
        total = 0
        if result.boxes is not None:
            total = len(result.boxes)
            for cls_id in result.boxes.cls:
                name = self.model.names[int(cls_id)]
                stats[name] = stats.get(name, 0) + 1
        
        stat_str = f"目标总数: {total}\n" + "-"*20 + "\n"
        for k, v in sorted(stats.items()):
            stat_str += f"{k}: {v}\n"
        
        if total > 0:
            if 'plastic' in stats or 'fishing' in stats:
                stat_str += "\n⚠️ 严重警告：发现塑料或渔具！优先清理"
            else:
                stat_str += "\n⚠️ 提示：发现水下垃圾"
                
        self.stat_text.setText(stat_str)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec_())
```

---

## 六、简易运行文档

### 📖 水下垃圾检测系统 - 快速上手指南

**版本**: 1.0  
**适用环境**: Windows 10/11, Python 3.9, Anaconda

---

#### 第1步：环境准备

1.  **安装 Anaconda** (如果尚未安装)。
2.  **创建虚拟环境**：
    ```bash
    conda create -n underwater_detect python=3.9
    conda activate underwater_detect
    ```
3.  **安装依赖库**：
    ```bash
    pip install ultralytics opencv-python PyQt5 torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
    ```
    *(注：如果没有NVIDIA显卡，去掉 `--index-url...` 部分即可安装CPU版)*

---

#### 第2步：文件准备

确保你的项目文件夹包含以下结构：
```text
Project_Root/
├── main.py              # 上面提供的代码
├── best.pt              # 【关键】训练好的12类水下垃圾模型权重
├── dataset/             # (可选) 7000张数据集图片
└── requirements.txt     # 依赖列表
```
> ⚠️ **注意**：必须将训练好的 `best.pt` 文件放在同一目录下，否则系统会加载默认的COCO模型（无法识别水下垃圾）。

---

#### 第3步：运行系统

在终端中运行：
```bash
python main.py
```

---

#### 第4步：功能使用

1.  **单张图片检测**：
    *   点击“📷 单张图片检测”。
    *   选择一张水下图片。
    *   右侧窗口显示标注框（不同颜色代表不同垃圾），左侧显示各类别数量。
    *   若发现 `plastic` 或 `fishing`，系统会弹出严重警告。

2.  **批量检测**：
    *   点击“📂 批量图片检测”。
    *   选择包含多张水下图片的文件夹。
    *   左下角列表显示每张图片的检测结果，点击列表项可在大图区域查看具体细节及垃圾分布。

3.  **摄像头/视频实时检测**：
    *   连接USB摄像头或加载ROV拍摄视频。
    *   点击“🎥 开启摄像头”或“🎬 选择视频检测”。
    *   系统实时框选12类垃圾，并动态更新统计面板。

4.  **参数调整**：
    *   在浑浊水体或光线不足时，可适当调低“置信度阈值”以提高召回率。

---

#### 第5步：结果保存 (扩展建议)

当前简易版直接在界面显示。若需保存：
*   **图片**：在代码 `detect_image` 函数末尾添加 `cv2.imwrite('garbage_result.jpg', annotated_img)`。
*   **报表**：在批量检测结束后，遍历 `self.batch_results` 写入 CSV 文件，包含文件名、各类垃圾数量、时间等信息，便于生成环保报告。

---

## 七、项目交付清单表

| 文件类型             | 内容说明                                     |
|----------------------|----------------------------------------------|
| **源码文件**         | `main.py` (PyQt5主程序), `utils/` (工具类)   |
| **UI资源**           | `.ui` 设计文件 (如需修改界面), 图标资源 `.qrc` |
| **模型权重**         | `best.pt` (12类水下垃圾专用模型，7000张数据训练) |
| **数据集**           | 7000张标注图片 (train/val 划分)               |
| **训练记录**         | `results.csv`, `confusion_matrix.png`, `PR曲线` |
| **文档教程**         | `README.md` (运行说明), `使用手册.pdf`       |
| **环境配置**         | `requirements.txt`, `environment.yml`        |

---


