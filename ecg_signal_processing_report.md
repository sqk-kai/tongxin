# 基于 MATLAB 的心电信号去噪、R 峰检测与 HRV 特征分析实验报告

## 摘要

心电信号（electrocardiogram, ECG）是反映心脏电生理活动的重要生物医学信号，也是心律失常识别与心血管疾病辅助诊断的重要依据。由于体表 ECG 信号幅值通常仅为毫伏量级，且有效频率成分主要集中于低频范围，实际采集过程中容易受到工频电磁干扰、基线漂移、肌电噪声和电极极化电位波动等多源噪声影响。上述干扰会造成 P 波、QRS 复合波和 T 波等关键波形成分失真，进而影响 R 峰定位、RR 间期计算和心率变异性分析的准确性。

本实验基于 MATLAB 平台，以 PTB 诊断数据库中的心电数据为处理对象，构建了完整的 ECG 信号处理流程。实验首先利用快速傅里叶变换分析原始信号频谱特征，识别 50 Hz 工频干扰、低频基线漂移和高频随机噪声；随后设计 50 Hz IIR 陷波器和 0.5-40 Hz 巴特沃斯带通滤波器，并采用零相位双向滤波方法抑制相位畸变；进一步利用 db5 小波多尺度分解与软阈值收缩方法实现非平稳噪声去除。在信号净化基础上，实验参考 Pan-Tompkins 算法思想完成 R 峰自动检测，并计算 RR 间期、平均心率、SDNN、RMSSD 和变异系数等 HRV 时域指标。结果显示，该数据段平均心率为 48.00 BPM，平均 RR 间期为 1279.55 ms，SDNN 为 228.20 ms，RMSSD 为 362.06 ms，变异系数为 17.83%，提示信号片段具有明显心动过缓特征，并伴随较高节律变异性。本实验验证了数字滤波、小波去噪和自动化峰值检测在生物医学信号处理中的工程应用价值。

**关键词：** 心电信号；数字滤波；零相位滤波；小波去噪；R 峰检测；心率变异性

## Abstract

Electrocardiogram (ECG) signals are essential biomedical signals for evaluating cardiac electrophysiological activity and supporting the diagnosis of arrhythmias and cardiovascular diseases. Surface ECG recordings are weak millivolt-level signals whose effective spectral components are mainly concentrated in the low-frequency range. In practical acquisition environments, ECG signals are susceptible to power-line interference, baseline wander, electromyographic noise, and electrode polarization artifacts. These disturbances may distort key waveform components, including P waves, QRS complexes, and T waves, thereby affecting R-peak localization, RR interval estimation, and heart rate variability (HRV) analysis.

In this experiment, ECG data from the PTB Diagnostic ECG Database were processed using MATLAB. A complete workflow was established, including spectral analysis, IIR notch filtering, Butterworth band-pass filtering, zero-phase forward-backward filtering, wavelet threshold denoising, Pan-Tompkins-based R-peak detection, and time-domain HRV feature extraction. Fast Fourier transform was first used to identify major noise components, including 50 Hz power-line interference, low-frequency baseline wander, and high-frequency random noise. A 50 Hz IIR notch filter and a 0.5-40 Hz Butterworth band-pass filter were then designed, and zero-phase filtering was applied to avoid phase distortion. In addition, db5 wavelet decomposition and soft-threshold shrinkage were used to suppress nonstationary noise. Based on the detected R-peak sequence, the mean heart rate was 48.00 BPM, the mean RR interval was 1279.55 ms, SDNN was 228.20 ms, RMSSD was 362.06 ms, and the coefficient of variation was 17.83%. The results indicate bradycardia characteristics and substantial rhythm variability in the analyzed segment. This experiment demonstrates the engineering value of digital filtering, wavelet denoising, and automatic feature extraction in biomedical signal processing.

**Keywords:** ECG; digital filtering; zero-phase filtering; wavelet denoising; R-peak detection; heart rate variability

## 1 引言

### 1.1 课程实验的目的

生物医学信号处理是现代电子信息工程与临床医学交叉融合的重要技术方向。心电信号能够反映心肌细胞去极化与复极化过程，是评估心脏节律状态、判断心律失常和分析心血管系统功能的重要依据。然而，实际体表采集的 ECG 信号幅值微弱、有效频带较窄，容易受到外部电磁环境、受试者生理活动和采集电极状态变化的影响。因此，如何从复杂噪声背景中提取稳定、可靠的心电特征，是数字信号处理在医学工程领域中的典型应用问题。

本课程实验的目的主要包括以下三个方面。第一，将采样定理、离散傅里叶变换、数字滤波器设计和小波多尺度分析等理论方法应用于真实 ECG 数据处理，建立从抽象数学模型到具体物理信号的工程理解。第二，比较 IIR 滤波、FIR 滤波与小波去噪在心电信号净化中的特点，设计能够抑制工频干扰、高频噪声和低频基线漂移的处理系统。第三，在信号预处理基础上实现 R 峰自动检测，提取 RR 间期序列并计算 HRV 统计指标，从而完成对心电节律特征的定量分析。

### 1.2 课程实验的要求

为保证实验结果具有较高的可靠性与可解释性，本实验在算法设计和结果分析方面提出如下要求。

首先，滤波器参数应依据心电信号频谱特性和主要噪声分布规律确定。陷波器需要在充分抑制 50 Hz 工频干扰的同时控制带宽，避免过度削弱 QRS 复合波的有效高频成分；带通滤波器则应兼顾低频基线漂移去除与 R 波尖峰形态保留。

其次，应严格控制相位失真。普通单向 IIR 滤波器具有非线性相位特性，可能使不同频率成分产生不同群延迟，导致 R 峰时间位置偏移。因此，本实验采用零相位双向滤波方法，以保持 ECG 各波形成分之间的真实时间关系。

再次，峰值检测算法应具有一定鲁棒性。针对低心率、基线起伏和潜在节律不齐等情况，R 峰检测过程应结合动态阈值和生理不应期约束，降低漏检与误检概率。

最后，实验应形成完整的评价体系，包括时域波形对比、频域噪声分析、滤波与小波重构效果比较、R 峰检测结果展示以及 HRV 指标统计分析。

### 1.3 实验平台 MATLAB

本实验采用 MATLAB R2026a 作为主要仿真与分析平台。MATLAB 具有高效的矩阵运算能力、成熟的信号处理函数库和便捷的可视化工具，适合完成复杂数字信号处理算法的快速验证。

实验主要使用 Signal Processing Toolbox 和 Wavelet Toolbox。Signal Processing Toolbox 用于快速傅里叶变换、巴特沃斯滤波器设计、IIR 陷波器设计、零相位双向滤波和峰值检测，涉及函数包括 `fft`、`butter`、`iirnotch`、`filtfilt` 和 `findpeaks`。Wavelet Toolbox 用于离散小波分解、阈值收缩与信号重构，涉及函数包括 `wavedec`、`wthresh` 和 `waverec`。

## 2 实验方法及其实现

### 2.1 实验数据

本实验选用的数据来自德国联邦物理技术研究所 PTB Diagnostic ECG Database。该数据库包含高质量临床真实心电记录，适合作为心电信号处理算法验证的数据来源。

实验提取的 ECG 序列来自 MATLAB 图形结构文件中的隐式数值矩阵。原始信号采样频率设为

$$
f_s = 1000\ \text{Hz}
$$

根据奈奎斯特-香农采样定理，

$$
f_s \ge 2f_{\max}
$$

正常与多数病理心电信号的有效高频成分通常集中在 100 Hz 以下，因此 1000 Hz 采样率能够有效避免频谱混叠，并为 R 峰定位和 RR 间期计算提供 1 ms 级时间分辨率。

### 2.2 心电信号的频谱和噪音分析

为了分析原始 ECG 信号中的噪声来源，实验采用离散傅里叶变换进行功率谱密度估计。对于长度为 \(N\) 的离散序列 \(x[n]\)，周期图功率谱密度可表示为

$$
P(f)=\frac{1}{Nf_s}\left|\sum_{n=0}^{N-1}x[n]e^{-j2\pi fn/f_s}\right|^2
$$

频谱分析表明，原始信号中主要存在三类噪声。第一类为 50 Hz 工频干扰，其频谱表现为 50 Hz 附近尖锐谱峰，主要由供电网络电磁耦合和导联线感应引起。第二类为低频基线漂移，能量主要集中于 0.5 Hz 以下，来源包括呼吸运动、电极接触状态变化和半电池电位波动。第三类为高频随机噪声，主要由肌电活动、前端放大器热噪声和采集环境扰动产生。

> 图 1 原始心电信号功率谱密度图

### 2.3 IIR 和 FIR 滤波器技术指标的确定

针对 50 Hz 工频干扰，实验设计窄带陷波器。陷波器中心频率设为

$$
f_0 = 50\ \text{Hz}
$$

其归一化角频率为

$$
\omega_0 = \frac{2\pi f_0}{f_s}=0.1\pi\ \text{rad/sample}
$$

品质因数设为 \(Q=35\)。根据品质因数与 -3 dB 带宽的关系，

$$
\Delta f=\frac{f_0}{Q}\approx 1.43\ \text{Hz}
$$

该设置能够集中抑制约 49.3-50.7 Hz 范围内的工频能量，同时尽量减少对邻近有效心电成分的影响。

对于带通滤波器，实验设定通带范围为 0.5-40 Hz。0.5 Hz 高通边界用于抑制呼吸和电极漂移引起的基线起伏；40 Hz 低通边界用于削弱肌电噪声，同时保留 QRS 复合波的主要频率成分。

### 2.4 IIR 和 FIR 滤波器设计

FIR 滤波器具有严格线性相位的优点，但在低截止频率和较窄过渡带条件下通常需要较高阶数，计算量和延迟较大。IIR 滤波器利用反馈结构，能够以较低阶数获得较陡峭的幅频响应，适合本实验的预处理需求。

本实验采用三阶巴特沃斯 IIR 带通滤波器。巴特沃斯滤波器具有通带最大平坦特性，其幅度平方响应为

$$
|H(j\Omega)|^2=\frac{1}{1+\left(\frac{\Omega}{\Omega_c}\right)^{2N}}
$$

通过双线性变换得到离散系统传递函数

$$
H(z)=\frac{\sum_{k=0}^{L}b_kz^{-k}}{1+\sum_{k=1}^{L}a_kz^{-k}}
$$

其中，\(b_k\) 和 \(a_k\) 分别为滤波器分子与分母系数。MATLAB 中可通过 `butter` 函数完成滤波器系数求解。

### 2.5 基于 IIR 和 FIR 心电信号滤波

单向 IIR 滤波器虽然幅频特性良好，但其非线性相位可能导致不同频率成分出现不同时间延迟。对于 ECG 信号而言，这种延迟会影响 QRS 复合波形态、R 峰定位和 RR 间期计算。

实验采用 `filtfilt` 函数进行前向-反向零相位滤波。设单次滤波器频率响应为 \(H(e^{j\omega})\)，双向滤波后的等效频率响应为

$$
H_{\text{eff}}(e^{j\omega})=H(e^{j\omega})H^\ast(e^{j\omega})=|H(e^{j\omega})|^2
$$

该方法能够抵消相位延迟，使等效系统相位为零，同时进一步增强阻带衰减效果。经陷波和带通滤波后，原始 ECG 信号中的工频周期振荡、高频毛刺和低频基线漂移均得到有效抑制。

> 图 2 原始信号与零相位滤波后信号时域对比图

### 2.6 心电信号峰值检测和特征提取

在滤波预处理基础上，实验参考 Pan-Tompkins 算法思想进行 R 峰检测。该算法通过微分、平方、移动窗口积分和自适应阈值筛选突出 QRS 复合波特征。

首先，采用五点微分算子增强 QRS 波群的斜率信息：

$$
y_d[n]=\frac{1}{8}\left(2x_f[n]+x_f[n-1]-x_f[n-3]-2x_f[n-4]\right)
$$

然后，对微分结果进行平方运算：

$$
y_s[n]=(y_d[n])^2
$$

平方运算能够统一信号极性并增强大斜率成分。随后进行移动窗口积分：

$$
y_i[n]=\frac{1}{W}\sum_{k=0}^{W-1}y_s[n-k]
$$

在 1000 Hz 采样率下，实验取 \(W=150\) 个采样点，对应 150 ms，基本覆盖典型 QRS 复合波持续时间。最后，通过动态阈值和最小峰间距约束筛选 R 峰。相邻候选峰最小间隔设置为 0.6 s，以减少同一 QRS 波群重复检测。

> 图 3 Pan-Tompkins 能量包络与 R 峰检测结果图

设检测到的 R 峰时间序列为 \(t_R\)，则 RR 间期定义为

$$
RR_i=t_R(i+1)-t_R(i)
$$

本实验得到 11 个有效 RR 间期，并计算主要 HRV 时域指标，如表 1 所示。

| 指标 | 数值 | 生理含义 |
| --- | ---: | --- |
| 平均心率 | 48.00 BPM | 低于静息成人常见参考范围，提示心动过缓特征 |
| 平均 RR 间期 | 1279.55 ms | 对应较长心动周期 |
| SDNN | 228.20 ms | 反映整体 RR 间期离散程度较高 |
| RMSSD | 362.06 ms | 反映相邻 RR 间期短时波动明显 |
| CV | 17.83% | 高于常用节律规整性经验阈值，提示节律不齐倾向 |

其中，SDNN 定义为

$$
\text{SDNN}=\sqrt{\frac{1}{K-1}\sum_{i=1}^{K}(RR_i-\overline{RR})^2}
$$

RMSSD 定义为

$$
\text{RMSSD}=\sqrt{\frac{1}{K-1}\sum_{i=1}^{K-1}(RR_{i+1}-RR_i)^2}
$$

变异系数定义为

$$
\text{CV}=\frac{\text{SDNN}}{\overline{RR}}\times100\%
$$

计算结果表明，该 ECG 片段平均心率为 48.00 BPM，低于静息成人常见参考范围；同时 SDNN、RMSSD 和 CV 均较高，说明 RR 间期波动明显，节律规整性较差。

### 2.7 分析与比较

IIR 零相位滤波适合处理频率位置明确的噪声，例如工频干扰、低频漂移和较宽频带的高频噪声。其优点是结构简单、计算效率高、滤波效果稳定；结合双向滤波后，还可以消除相位延迟。然而，由于 ECG 信号的有效成分与噪声在部分频段存在重叠，固定频带滤波可能对 R 波尖峰和局部波形细节产生一定削弱。

小波去噪能够从多尺度角度分析非平稳信号。实验采用 db5 小波进行八层分解，低频基线漂移主要集中在最高层近似分量，高频随机噪声主要分布于若干细节分量中。对高频细节系数进行软阈值收缩：

$$
\hat{w}=\operatorname{sgn}(w)\max(|w|-\lambda,0)
$$

再通过逆小波变换重构信号。实验测得小波重构均方误差为

$$
\text{MSE}=\frac{1}{N}\sum_{n=0}^{N-1}\left(x[n]-\hat{x}[n]\right)^2=0.000046
$$

结果说明，小波去噪在抑制非平稳噪声的同时能够较好保持 R 波幅值与斜率特征。综合比较可知，IIR 零相位滤波适合作为标准预处理方法，小波去噪则适用于对波形细节保真要求更高的场景。

> 图 4 多尺度小波去噪重构对比图

## 3 结束语

本实验围绕心电信号去噪、R 峰检测和 HRV 特征提取构建了完整的数字信号处理流程。通过频谱分析，实验明确识别了原始信号中的 50 Hz 工频干扰、低频基线漂移和高频随机噪声；通过陷波器、巴特沃斯带通滤波器和零相位双向滤波，有效提升了心电信号质量；通过小波多尺度分析与软阈值收缩，进一步验证了非平稳噪声抑制方法在 ECG 处理中的优势。

在特征提取方面，实验基于 Pan-Tompkins 算法思想实现了 R 峰自动检测，并由 RR 间期序列计算 HRV 时域指标。结果显示，该信号片段平均心率为 48.00 BPM，平均 RR 间期为 1279.55 ms，SDNN 为 228.20 ms，RMSSD 为 362.06 ms，CV 为 17.83%。这些结果提示该片段具有心动过缓特征，并伴随明显节律变异。需要说明的是，本实验结论主要用于课程实验和工程分析，正式临床判断仍需结合多导联心电图、病史资料及专业医师诊断。

总体而言，本实验体现了数字信号处理理论在生物医学信号分析中的实际价值，为后续开展自适应滤波、多导联 ECG 分析和智能辅助诊断研究奠定了基础。

## 4 参考文献

[1] 高西全，丁玉美. 数字信号处理（第四版）. 西安电子科技大学出版社.

[2] Pan J, Tompkins W J. A real-time QRS detection algorithm. IEEE Transactions on Biomedical Engineering, 1985, BME-32(3): 230-236.

[3] Oppenheim A V, Schafer R W. Discrete-Time Signal Processing. 3rd ed. Pearson, 2010.

[4] Mallat S. A theory for multiresolution signal decomposition: the wavelet representation. IEEE Transactions on Pattern Analysis and Machine Intelligence, 1989, 11(7): 674-693.

[5] MathWorks. Signal Processing Toolbox User's Guide. MathWorks Documentation.

[6] MathWorks. Wavelet Toolbox User's Guide. MathWorks Documentation.

[7] Goldberger A L, Amaral L A N, Glass L, et al. PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals. Circulation, 2000, 101(23): e215-e220.

## 5 附录

### 附录 A MATLAB 核心处理流程

```matlab
fs = 1000;
f0 = 50;
Q = 35;

wo = f0 / (fs / 2);
bw = wo / Q;
[bn, an] = iirnotch(wo, bw);

[bb, ab] = butter(3, [0.5 40] / (fs / 2), 'bandpass');
ecg_notch = filtfilt(bn, an, ecg_raw);
ecg_filt = filtfilt(bb, ab, ecg_notch);

window = round(0.150 * fs);
diff_sig = filter([2 1 0 -1 -2] / 8, 1, ecg_filt);
square_sig = diff_sig .^ 2;
integral_sig = movmean(square_sig, window);

[~, locs] = findpeaks(integral_sig, ...
    'MinPeakDistance', round(0.6 * fs), ...
    'MinPeakHeight', mean(integral_sig));

r_time = locs / fs;
rr = diff(r_time);
hr = 60 / mean(rr);
sdnn = std(rr * 1000);
rmssd = sqrt(mean(diff(rr * 1000).^2));
cv = sdnn / mean(rr * 1000) * 100;
```

### 附录 B 建议插入图表

图 1 原始心电信号功率谱密度图。

图 2 原始信号与零相位滤波后信号时域对比图。

图 3 Pan-Tompkins 能量包络与 R 峰检测结果图。

图 4 多尺度小波去噪重构对比图。
