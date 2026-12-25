# Video5

<details>
<summary>🇬🇧 English</summary>

## Video5 — Automated x265, SVT-AV1-HDR & x264 Calibration Tool for Releasers

**Video5** is not another GUI wrapper around blind presets, but an **engineering tool for video signal analysis and mathematical codec parameter synthesis** covering **x265 (HEVC 10-bit)**, **SVT-AV1-HDR (`libsvtav1`)**, and **x264 (AVC 8/10-bit)**. Forget "eyeballed" templates, endless batch scripts, and manual track muxing — the app first measures the physical characteristics of a specific film, then computes the encoding geometry and codec parameters from source analysis to the final MKV.

---

### Why Video5 Delivers Predictable Results Without Blind Templates

* **Deep 16-Frame Analysis & Source-Specific Parameter Synthesis**
  Instead of generic presets, Video5 scans 16 points across the movie, measures the Laplacian film grain index, luminance, dark-scene ratio, and chroma (with protection for B&W cinema and noir) — and for the carrier type (*Digital/IMAX, Modern 35mm, Classic 35mm, 16mm/Archive, Dark/Noir, Animation*) mathematically computes the optimal `CRF`, VBV ceiling (`vbv-maxrate` / `vbv-bufsize` scaled by frame area), block geometry (`CTU`, `qg-size`, `min-cu-size`, `merange`, `ref`, `deblock`), and psychovisual settings (`aq-mode`, `psy-rd`, `mcstf`).
* **Single-Pass Per-Scene Encoding for x265 & SVT-AV1 (10–35% Bitrate Savings)**
  Powered by the Rust `video5_core` engine (PyO3 + Rayon), Video5 performs scene cut detection, 10-bit grain/motion/banding auditing, and audio demuxing in a single sequential pass, adapting encoding parameters per shot instead of setting a conservative global `CRF` for the hardest 15–20% of the film — delivering **10–35% smaller files** with no loss in visual quality.
* **Transparent FFmpeg Command with Live Tooltips**
  No black box: the full FFmpeg command line is visible across the entire window right above the progress bar. Hover over any flag, video filter, `-x265-params`, or `-svtav1-params` option to see a tooltip explaining **what the parameter does and why it was chosen for this specific film**.
* **Smart Crop, DVD VOB & Hybrid Telecine / Deinterlace**
  Automatic black-bar detection with visual frame verification, seamless joining of sequential DVD `VTS_XX_1..N.VOB` files, extraction of the original 16-color subtitle palette from `.IFO`, and smart detection of interlacing and hybrid Soft+Hard telecine (`bwdif`, `bwdif 2×`, `ivtc`, `fieldmatch`).
* **Adaptive UHD HDR10 → SDR Tonemapping, Tone Curves & Grain-Aware Downscaling**
  When downscaling 4K UHD to 1080p/720p, Video5 reads the UHD master's peak luminance in nits (`MaxCLL` / `Mastering display`), enables dynamic peak detection (`peak_detect=true`) in `libplacebo` (`bt.2446a`, `spline`, `st2094-40`, etc.), and tunes `contrast_recovery` to scene brightness and dark-frame share. Based on the measured grain index, it automatically picks the downscaling kernel (`ewa_lanczossharp`, `spline36`, or `mitchell`), or preserves true **HDR10 (`SMPTE ST 2086`, BT.2020 PQ)**. A built-in **16-frame Adobe `.acv` curves & saturation editor** combines auto color balance with independent **Shadows** and **Highlights** tone lift curves and live **Saturation** control with instant Before/After preview across all 16 frames.
* **Flexible Audio Processing & Clean MKV Muxing**
  For mono and stereo (`1.0 / 2.0`), choose **Opus** (`opusenc`), **AAC (MP4)**, or **Copy** (direct stream copy without re-encoding; multichannel `5.1+` tracks are skipped in copy mode for manual muxing if needed). A dedicated **"Loudnorm normalization"** toggle (enabled by default, `-16.0 LUFS`) controls two-pass EBU R128 loudness normalization. The final container is muxed via `mkvmerge`, preserving chapters and subtitles.
* **10×15s Test Encode Before the Full Run**
  Verify picture quality, grain retention, and bitrate on 10 key segments of the film in a couple of minutes before committing to a multi-hour encode.

---

**Result:** instead of 40 minutes of manual calculations, trial runs, and muxing across three different programs — **3 minutes of setup and a predictable, clean 10-bit HEVC release with no smearing or banding**.

</details>

<details>
<summary>🇷🇺 Русский</summary>

## Video5 — инструмент автоматической калибровки x265, SVT-AV1-HDR и x264 для релизеров

**Video5** — это не очередная графическая оболочка со слепыми пресетами, а **инженерный инструмент анализа видеосигнала и математического синтеза параметров кодека** для **x265 (HEVC 10-bit)**, **SVT-AV1-HDR (`libsvtav1`)** и **x264 (AVC 8/10-bit)**. Забудьте о шаблонах «на глаз», бесконечных батниках и ручной сборке дорожек — программа сначала измеряет физические характеристики конкретного фильма, а затем скрупулёзно рассчитывает геометрию кодирования и параметры кодека от разбора исходника до готового MKV.

---

### Почему Video5 даёт предсказуемый результат без слепых шаблонов

* **Глубокий 16-кадровый анализ и синтез параметров под конкретный исходник**
  Вместо универсальных пресетов программа сканирует 16 точек фильма, измеряет индекс плёночного зерна по лапласиану, яркость, долю тёмных сцен и цветность (с защитой чёрно-белого кино и нуара) — и под характер носителя (*Цифра/IMAX, Современная 35mm, Классическая 35mm, 16mm/Архив, Тёмные/Нуар, Анимация*) математически рассчитывает оптимальный `CRF`, VBV-потолок (`vbv-maxrate` / `vbv-bufsize` по площади кадра), геометрию блоков (`CTU`, `qg-size`, `min-cu-size`, `merange`, `ref`, `deblock`) и психовизуальные параметры (`aq-mode`, `psy-rd`, `mcstf`).
* **Однопроходное посценное кодирование для x265 и SVT-AV1 (экономия 10–35% битрейта)**
  На базе Rust-модуля `video5_core` (PyO3 + Rayon) программа за один последовательный проход находит склейки, проводит 10-битный аудит зерна/движения/бандинга и извлекает аудиодорожки, подбирая параметры индивидуально для каждой сцены — в реальных тестах это даёт **10–35% экономии объёма** без потери визуального качества.
* **Прозрачная команда FFmpeg с живыми подсказками**
  Никакого «чёрного ящика»: полная строка FFmpeg видна на всю ширину окна прямо над панелью прогресса. Наведите курсор на любой флаг, видеофильтр или параметр внутри `-x265-params` / `-svtav1-params` — и всплывёт карточка с объяснением, **что делает этот параметр и почему он выбран именно для этого фильма**.
* **Умный кроп, DVD VOB и деинтерлейс / гибридный телесин**
  Автопоиск чёрных полос с визуальной проверкой по кадрам, склейка последовательных DVD `VTS_XX_1..N.VOB`, извлечение 16-цветной палитры субтитров из `.IFO` и автоматическая детекция интерлейса и гибридного Soft+Hard телесина (`bwdif`, `bwdif 2×`, `ivtc`, `fieldmatch`).
* **Адаптивный тонмаппинг UHD HDR10 → SDR, тональные кривые и умный даунскейл под зерно**

* **Гибкая работа со звуком и чистая сборка MKV**
  Для моно и стерео (`1.0 / 2.0`) доступен выбор формата: **Opus** (`opusenc`), **AAC (MP4)** или **Без кодирования** (прямое копирование дорожек без пережатия; многоканальные `5.1+` в режиме копирования пропускаются для ручного муксинга при необходимости). Отдельная галочка **«Нормализация loudnorm»** (включена по умолчанию, `-16.0 LUFS`) управляет двухпроходным выравниванием громкости по стандарту EBU R128. Финальный контейнер собирается через `mkvmerge` с сохранением глав и субтитров.
* **Тест 10×15 секунд перед полным прогоном**
  Проверьте картинку, зерно и битрейт на 10 ключевых фрагментах фильма за пару минут до запуска многочасового кодирования.

---

**Результат:** вместо 40 минут ручных расчётов, пробных прогонов и склейки в трёх разных программах — **3 минуты настройки и предсказуемый, чистый 10-bit HEVC-релиз без мыла и бандинга**.

</details>

<details>
<summary>🇨🇳 中文</summary>

## Video5 — 面向压制组的 x265 (HEVC 10-bit) 自动校准工具

**Video5** 不是又一个套用盲目预设的图形外壳，而是一款**面向视频信号分析与编码参数数学合成的工程工具**。告别凭感觉套模板、繁琐的批处理脚本和手动封装音轨——程序先测量具体影片的物理特征，再从源片解析到最终 MKV 成品精确计算编码几何与 `x265-params` 参数。

---

### 为什么 Video5 无需盲目模板也能获得可预测的画质

* **深度 16 帧采样分析与按片定制参数**
  摒弃通用预设，程序扫描影片 16 个关键点，测量拉普拉斯胶片颗粒指数、亮度、暗场比例与色度（对黑白电影和黑色电影有专门保护）——并针对片源载体类型（*数字/IMAX、现代 35mm、经典 35mm、16mm/档案片、暗场/黑色电影、动画*）数学计算最优 `CRF`、VBV 上限（按画面面积计算的 `vbv-maxrate` / `vbv-bufsize`）、块几何（`CTU`、`qg-size`、`min-cu-size`、`merange`、`ref`、`deblock`）以及心理视觉参数（`aq-mode`、`psy-rd`、`mcstf`）。
* **分场景编码模式（节省 10–35% 码率）**
  依托 Rust `video5_core` 引擎，程序将影片切分为独立场景并按镜头动态分配编码参数，不再为了最难压的 15–20% 片段而在全片套用保守的全局 `CRF`。复杂的暗场与高颗粒镜头获得充足码率，纯净对话和静态画面不再浪费比特——实测可在不损失观感的前提下**减少 10–35% 文件体积**。
* **完全透明的 FFmpeg 命令与实时参数提示**
  拒绝“黑箱”：完整的 FFmpeg 命令行横向展示在进度条上方。鼠标悬停在任意参数、视频滤镜或 `-x265-params` 选项上，即可弹出卡片说明**该参数的作用以及为何为当前影片选择此值**。
* **智能黑边裁剪、DVD VOB 拼接与反交错**
  自动检测黑边并支持逐帧可视化核验，无缝拼接连续 DVD `VTS_XX_1..N.VOB`，从 `.IFO` 提取原始 16 色字幕调色板，并内置交错检测（`idet` + `bwdif`）。
* **自适应 UHD HDR10 → SDR 色调映射与按颗粒匹配的缩放**
  将 4K UHD 压制为 1080p/720p 时，程序读取 UHD 母版的峰值亮度（`MaxCLL` / `Mastering display`），在 `libplacebo` 中启用动态峰值检测（`peak_detect=true`，支持 `bt.2446a`、`spline`、`st2094-40` 等），并根据场景亮度与暗帧比例微调局部对比度恢复（`contrast_recovery`），防止高光过曝与暗部死黑。根据实测颗粒指数自动匹配缩放算法（纯净数字/动画用 `ewa_lanczossharp`，现代 35mm 与黑色电影用 `spline36`，高颗粒经典 35mm 与 16mm 用 `mitchell` 以避免振铃与“沙砾感”），也可完整保留 **HDR10（`SMPTE ST 2086`、BT.2020 PQ）** 元数据。针对偏色或褪色片源，内置 **16 帧自动色彩平衡**（默认关闭），可生成 Photoshop 曲线（`.acv`）并在全部 16 帧上即时对比“处理前 / 处理后”。
* **灵活的音频处理与纯净 MKV 封装**
  单声道与立体声（`1.0 / 2.0`）支持 **Opus**（`opusenc`）、**AAC (MP4)** 或 **不重编码**（直接拷贝音轨；复制模式下 `5.1+` 多声道可跳过以便按需手动封装）。独立的 **“loudnorm 响度标准化”** 开关（默认开启，`-16.0 LUFS`）控制 EBU R128 两遍响度均衡。最终通过 `mkvmerge` 封装并保留章节与字幕。
* **正式压制前 10×15 秒快速试压**
  在启动数小时正式压制前，仅需几分钟即可对影片 10 个代表性片段检验画质、颗粒保留度与码率。

---

**效果：** 原本需要 40 分钟的手动计算、反复试压和跨三个软件封装，如今只需 **3 分钟配置，即可产出可预测、干净无涂抹、无色带的 10-bit HEVC 成品**。

</details>