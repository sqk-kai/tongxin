# 基于 MATLAB 的心电信号去噪、R 峰检测与 HRV 特征分析实验报告

## 摘要

心电信号（electrocardiogram, ECG）是评估心脏电生理活动、识别心律失常及辅助诊断心血管疾病的重要生物医学信号。然而，体表采集的 ECG 信号幅值通常仅为毫伏量级，易受到工频电磁干扰、肌电噪声、基线漂移以及电极极化电位波动等多源噪声影响，导致 P 波、QRS 复合波和 T 波等关键形态特征发生畸变。本文以 PTB 诊断数据库中的心电数据为对象，基于 MATLAB 平台构建了完整的心电信号处理流程，包括原始数据读取、频谱分析、IIR 陷波与带通零相位滤波、小波阈值去噪、Pan-Tompkins R 峰检测以及心率变异性（heart rate variability, HRV）时域指标计算。实验采用 50 Hz 陷波器抑制工频干扰，采用 0.5-40 Hz 巴特沃斯带通滤波器消除基线漂移与高频噪声，并通过 `filtfilt` 双向滤波避免 IIR 滤波引起的群延迟。进一步地，利用 db5 小波进行多尺度分解与软阈值收缩，实现对非平稳噪声的有效抑制。基于检测到的 R 峰序列计算得到平均心率为 48.00 BPM，平均 RR 间期为 1279.55 ms，SDNN 为 228.20 ms，RMSSD 为 362.06 ms，变异系数为 17.83%。结果表明，该信号表现出明显的心动过缓特征，并伴随较高的节律离散性，提示存在心律不齐倾向。本实验验证了数字滤波、小波分析与时域特征提取方法在生物医学信号处理中的工程适用性。

**关键词：** 心电信号；数字滤波；零相位滤波；小波去噪；Pan-Tompkins 算法；R 峰检测；心率变异性

## Abstract

Electrocardiogram (ECG) signals provide essential information for evaluating cardiac electrophysiological activity, detecting arrhythmias, and supporting cardiovascular diagnosis. Nevertheless, surface ECG recordings are typically weak millivolt-level bioelectrical signals and are highly susceptible to power-line interference, electromyographic noise, baseline wander, and electrode polarization artifacts. These disturbances may distort key waveform components, including P waves, QRS complexes, and T waves. In this experiment, ECG data from the PTB Diagnostic ECG Database were processed in MATLAB through a complete workflow involving data extraction, spectral analysis, IIR notch and band-pass zero-phase filtering, wavelet threshold denoising, Pan-Tompkins-based R-peak detection, and time-domain heart rate variability (HRV) analysis. A 50 Hz notch filter was used to suppress power-line interference, while a 0.5-40 Hz Butterworth band-pass filter was applied to remove baseline wander and high-frequency noise. Forward-backward filtering with `filtfilt` was adopted to eliminate phase distortion introduced by conventional one-pass IIR filtering. In addition, db5 wavelet decomposition and soft-threshold shrinkage were employed for multiscale denoising of nonstationary noise components. Based on the detected R-peak sequence, the mean heart rate was 48.00 BPM, the mean RR interval was 1279.55 ms, SDNN was 228.20 ms, RMSSD was 362.06 ms, and the coefficient of variation was 17.83%. These results indicate apparent bradycardia and substantial rhythm irregularity, suggesting a tendency toward arrhythmia. The experiment demonstrates the practical value of digital filtering, wavelet analysis, and time-domain feature extraction in biomedical signal processing.

**Keywords:** ECG; digital filtering; zero-phase filtering; wavelet denoising; Pan-Tompkins algorithm; R-peak detection; heart rate variability

## 1 引言

生物医学信号处理是电子信息工程与临床医学交叉融合的重要研究方向。完整、稳定且低噪声的心电信号是分析心脏电生理活动、识别心律异常以及评估心血管系统状态的重要依据。由于心电信号幅值微弱、有效频带较窄，并且采集环境复杂，原始 ECG 数据往往混杂多种干扰成分。典型噪声包括由供电网络耦合产生的 50 Hz 工频干扰、由呼吸运动和电极接触状态变化引起的低频基线漂移，以及由骨骼肌活动和前端放大电路引入的高频随机噪声。

上述噪声会显著降低心电波形的可解释性。例如，低频漂移会改变 ST 段基准位置，高频肌电噪声可能掩盖 P 波和 T 波，工频干扰则会在全时段引入周期性振荡。若不进行有效预处理，后续 R 峰检测、RR 间期计算和 HRV 特征分析均可能产生偏差。因此，本实验围绕心电信号的频域分析、数字滤波、小波去噪和自动化特征提取展开，旨在建立从离散时间信号处理理论到临床生理信号工程应用的完整分析链条。

## 2 实验目的与技术要求

### 2.1 实验目的

本实验的主要目标如下：

1. **实现理论与工程实践的结合。** 将采样定理、离散傅里叶变换、数字滤波器设计和多尺度小波分析等离散时间信号处理方法应用于真实心电数据，形成对生理信号频谱结构与噪声分布规律的工程认识。
2. **构建系统化噪声抑制流程。** 分析并比较 IIR 滤波、FIR 滤波和小波去噪在 ECG 处理中的幅频特性、相频特性和保真能力，设计能够抑制工频干扰、高频噪声及低频基线漂移的信号净化方案。
3. **完成心电生理特征量化提取。** 在去噪信号基础上复现 Pan-Tompkins R 峰检测思想，提取 RR 间期序列，计算 HRV 时域统计指标，并给出具有工程依据的生理状态分析。

### 2.2 技术要求

为保证处理结果的可靠性，实验应满足以下要求：

1. **合理设定滤波器技术指标。** 结合 ECG 有效频谱范围与噪声分布特征，确定陷波器中心频率、品质因数、带通滤波器截止频率和阻带衰减要求，在噪声抑制与波形保真之间取得平衡。
2. **严格控制相位失真。** 由于单向 IIR 滤波器具有非线性相位特性，可能引起 QRS 复合波时间位置偏移，因此需采用零相位双向滤波方法，保证 R 峰位置、RR 间期和 ST 段等时域特征的真实性。
3. **提高病理状态下的检测稳定性。** R 峰检测算法应具有动态阈值调节能力，并结合生理不应期约束，降低基线漂移、低心率和节律不齐情况下的漏检与误检风险。
4. **形成综合评价体系。** 分析内容应覆盖处理前后的时域波形、频域能量分布、去噪重构误差和 HRV 时域参数，输出规范图表和数据汇总结果。

## 3 实验平台与数据来源

### 3.1 实验平台

本实验采用 MATLAB R2026a 作为主要仿真与开发平台。MATLAB 具备高效的矩阵运算能力、成熟的信号处理函数库以及便捷的数据可视化功能，适合完成数字信号处理算法原型验证。

实验主要依赖以下工具箱：

- **Signal Processing Toolbox。** 用于 FFT 频谱分析、巴特沃斯滤波器设计、IIR 陷波器设计、零相位双向滤波以及峰值检测。涉及的核心函数包括 `fft`、`butter`、`iirnotch`、`filtfilt` 和 `findpeaks`。
- **Wavelet Toolbox。** 用于一维离散小波分解、阈值收缩与信号重构。涉及的核心函数包括 `wavedec`、`wthresh` 和 `waverec`。

### 3.2 实验数据

实验数据来源于德国联邦物理技术研究所 PTB Diagnostic ECG Database。该数据库包含高质量临床心电记录，适合作为心电信号处理与算法验证的基准数据。

本实验处理的 ECG 序列由 MATLAB 图形结构文件（`.fig`）中的隐式数值矩阵提取，采样频率设定为

$$
f_s = 1000\ \text{Hz}
$$

根据奈奎斯特-香农采样定理，

$$
f_s \ge 2f_{\max}
$$

正常及多数病理心电信号的主要有效频率成分通常集中在 100 Hz 以下，因此 1000 Hz 的采样率能够充分避免频谱混叠，并为 R 峰定位和 RR 间期计算提供 1 ms 级时间分辨率。

## 4 心电信号频谱与噪声分析

为分析原始 ECG 波形中噪声成分的频率分布，实验采用离散傅里叶变换进行功率谱密度估计。对于长度为 \(N\) 的离散序列 \(x[n]\)，其周期图功率谱密度可表示为

$$
P(f)=\frac{1}{Nf_s}\left|\sum_{n=0}^{N-1}x[n]e^{-j2\pi fn/f_s}\right|^2
$$

通过对原始信号进行 FFT 并映射到对数坐标后，可观察到以下典型噪声特征：

1. **50 Hz 工频干扰。** 在 50 Hz 处存在尖锐谱峰，说明采集过程中受到供电网络电磁耦合影响。该干扰通常表现为叠加在 ECG 上的稳定正弦振荡。
2. **低频基线漂移。** 在 0.5 Hz 以下存在明显能量积聚，主要来源于呼吸运动、电极与皮肤接触状态变化以及半电池电位缓慢波动。
3. **高频随机噪声。** 在较高频段存在连续背景能量，主要由肌电干扰、前端电路热噪声及采集环境随机扰动引起。

> 图 1 建议展示原始心电信号功率谱密度曲线，并突出 50 Hz 工频谱峰和低频基线漂移能量集中区域。

## 5 数字滤波器设计与零相位滤波

### 5.1 陷波滤波器设计

针对 50 Hz 工频干扰，实验采用窄带 IIR 陷波器。陷波器中心频率设为

$$
f_0 = 50\ \text{Hz}
$$

其归一化角频率为

$$
\omega_0 = \frac{2\pi f_0}{f_s}=0.1\pi\ \text{rad/sample}
$$

品质因数设为 \(Q=35\)。根据品质因数与 -3 dB 带宽之间的关系，

$$
\Delta f = \frac{f_0}{Q}\approx 1.43\ \text{Hz}
$$

该设计能够集中抑制约 49.3-50.7 Hz 范围内的工频能量，尽量减少对 QRS 复合波中邻近频率有效成分的影响。

### 5.2 带通滤波器设计

为同时抑制低频基线漂移和高频噪声，实验采用三阶巴特沃斯 IIR 带通滤波器，通带范围设为 0.5-40 Hz。其中，0.5 Hz 高通边界可有效削弱呼吸及电极漂移引起的低频波动；40 Hz 低通边界可抑制肌电噪声，同时保留 R 波尖峰和 QRS 复合波的主要频率成分。

巴特沃斯滤波器具有通带最大平坦特性，其模拟原型幅度平方响应为

$$
|H(j\Omega)|^2=\frac{1}{1+\left(\frac{\Omega}{\Omega_c}\right)^{2N}}
$$

经过双线性变换后，可得到离散系统传递函数

$$
H(z)=\frac{\sum_{k=0}^{L}b_kz^{-k}}{1+\sum_{k=1}^{L}a_kz^{-k}}
$$

其中 \(b_k\) 和 \(a_k\) 分别为滤波器分子与分母系数。

### 5.3 零相位双向滤波

普通单向 IIR 滤波器虽然阶数低、幅频特性良好，但其非线性相位可能导致不同频率成分产生不同群延迟。对于 ECG 信号而言，这种时间偏移会影响 R 峰定位、RR 间期计算以及 ST 段形态分析。

实验采用 MATLAB 的 `filtfilt` 函数实现前向-反向双向滤波。设前向滤波器频率响应为 \(H(e^{j\omega})\)，经过正向滤波、时间反转、反向滤波和再次反转后，等效频率响应为

$$
H_{\text{eff}}(e^{j\omega})=H(e^{j\omega})H^\ast(e^{j\omega})=|H(e^{j\omega})|^2
$$

因此，等效系统相位为零，能够避免由滤波器相位特性引起的波形时间偏移。同时，由于幅度响应被平方，阻带衰减效果进一步增强。

> 图 2 建议展示原始信号与陷波、带通双向滤波后信号的时域对比，重点呈现基线校正效果和 QRS 峰值位置保持情况。

## 6 小波去噪方法

传统频域滤波方法通常假设信号与噪声在频带上可以清晰分离。然而，心电信号具有非平稳特性，QRS 波群的瞬态高频分量可能与肌电噪声发生频谱重叠，低频 T 波成分也可能与基线漂移存在交叉。因此，固定频带滤波在某些情况下可能造成有效波形成分削弱。

小波变换能够同时提供时间和频率局部化能力，更适合分析非平稳生物医学信号。连续小波变换定义为

$$
W_x(a,b)=\frac{1}{\sqrt{a}}\int_{-\infty}^{\infty}x(t)\psi^\ast\left(\frac{t-b}{a}\right)\,dt
$$

其中 \(a\) 为尺度因子，\(b\) 为平移因子，\(\psi(t)\) 为母小波。本实验采用 db5 小波进行八层离散小波分解。db5 小波具有紧支撑和较好的形态匹配能力，适合刻画 QRS 复合波的快速变化特征。

在八层分解后，极低频基线漂移主要集中于最高层近似分量 \(A_8\)，实验通过置零或抑制该分量实现基线漂移去除。对于高频细节分量 \(D_1\) 至 \(D_4\)，采用软阈值收缩进行降噪：

$$
\hat{w}=\operatorname{sgn}(w)\max(|w|-\lambda,0)
$$

与硬阈值相比，软阈值能够减少突变截断引起的局部振荡和伪影。最终通过逆离散小波变换重构得到去噪信号。实验测得小波去噪重构均方误差为

$$
\text{MSE}=0.000046
$$

说明小波方法在抑制非平稳噪声的同时具有较好的波形保真能力。

> 图 3 建议展示原始信号、小波重构信号和残差噪声分量的对比。

## 7 R 峰检测与 HRV 特征提取

### 7.1 Pan-Tompkins 检测流程

滤波后的 ECG 信号进入 R 峰检测模块。实验参考 Pan-Tompkins 算法思想，通过微分、平方、移动窗口积分和自适应峰值筛选实现 QRS 复合波增强。

首先，采用五点微分算子突出 QRS 波群的斜率特征：

$$
y_d[n]=\frac{1}{8}\left(2x_f[n]+x_f[n-1]-x_f[n-3]-2x_f[n-4]\right)
$$

随后，对微分结果进行逐点平方：

$$
y_s[n]=(y_d[n])^2
$$

平方运算能够统一信号极性，并增强高斜率、大幅度的 R 波成分。之后，采用移动窗口积分提取 QRS 能量包络：

$$
y_i[n]=\frac{1}{W}\sum_{k=0}^{W-1}y_s[n-k]
$$

结合 1000 Hz 采样率，窗口宽度取 \(W=150\) 个采样点，对应 150 ms，能够覆盖典型 QRS 复合波持续时间。

在峰值筛选阶段，算法结合动态幅值阈值和生理不应期约束。相邻候选峰的最小间隔设置为 0.6 s，可有效降低同一 QRS 波群被重复检测的概率，并适应低心率或节律不齐数据中的 R 峰分布。

> 图 4 建议展示 Pan-Tompkins 能量包络曲线及最终识别出的 R 峰位置。

### 7.2 RR 间期与 HRV 指标

设检测到的 R 峰时间序列为 \(t_R\)，则 RR 间期序列定义为

$$
RR_i=t_R(i+1)-t_R(i)
$$

本实验在目标数据段中稳定提取 11 个有效 RR 间期。基于该序列计算得到的主要时域 HRV 指标如下：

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

从结果看，该 ECG 片段平均心率为 48.00 BPM，低于静息成人常见的 60-100 BPM 参考范围，表现出心动过缓特征。同时，SDNN、RMSSD 和 CV 均处于较高水平，说明 RR 间期波动显著，节律规整性较差，提示可能存在心律不齐倾向。需要说明的是，本实验分析基于有限长度数据片段，相关结论可作为工程辅助判断，正式临床诊断仍需结合多导联心电图、病史及专业医师判读。

## 8 IIR 滤波与小波去噪结果比较

IIR 滤波方法本质上是在频域构造固定选频系统，适合处理频率位置明确的噪声，例如 50 Hz 工频干扰和宽带高频噪声。其优点是阶数低、计算效率高、实现简洁；结合 `filtfilt` 后还可避免相位延迟问题。然而，由于 ECG 的有效成分与噪声在部分频段存在重叠，单纯依赖固定频带滤波可能削弱 R 波尖峰或影响局部形态细节。

小波去噪通过多尺度分解将信号映射到不同时间-频率尺度，在处理非平稳噪声时更具灵活性。实验结果显示，小波软阈值方法能够有效去除高频毛刺和低频漂移，同时较好保留 R 波幅值和斜率信息。与 IIR 带通滤波相比，小波方法在形态保真方面更具优势，但其参数选择依赖母小波类型、分解层数和阈值策略，工程实现复杂度相对更高。

综合而言，IIR 零相位滤波适合作为 ECG 标准预处理流程，用于快速抑制主要噪声；小波去噪适合在高噪声、非平稳或对波形细节保真要求较高的场景中进一步优化信号质量。

## 9 结论

本实验围绕心电信号去噪与特征提取建立了较完整的数字信号处理流程。首先，通过 FFT 频谱分析识别出原始 ECG 中的 50 Hz 工频干扰、低频基线漂移和高频随机噪声。随后，设计了 50 Hz 窄带陷波器和 0.5-40 Hz 三阶巴特沃斯带通滤波器，并采用零相位双向滤波技术有效避免了 IIR 滤波引起的时间偏移。进一步地，通过 db5 小波多尺度分解与软阈值收缩实现了非平稳噪声抑制，重构 MSE 达到 0.000046，体现出较好的降噪保真效果。

在特征提取方面，实验基于 Pan-Tompkins 算法思想完成了 R 峰自动检测，并由 RR 间期序列计算得到多项 HRV 时域指标。结果显示，平均心率为 48.00 BPM，平均 RR 间期为 1279.55 ms，SDNN 为 228.20 ms，RMSSD 为 362.06 ms，CV 为 17.83%。这些指标共同表明该信号片段存在明显心动过缓特征，并伴随较高的节律变异性。

总体来看，本实验验证了数字滤波、小波分析和自动化峰值检测算法在生物医学信号处理中的有效性。通过将离散时间信号处理理论应用于真实心电数据分析，可以实现从噪声抑制、波形重构到生理参数量化的完整工程闭环，为后续开展自适应滤波、智能诊断和多导联 ECG 模式识别研究奠定基础。

> 图 5 建议展示实验综合结果界面，包括滤波前后波形、R 峰标记、RR 间期序列和 HRV 指标汇总。

## 参考文献

[1] 高西全，丁玉美. 数字信号处理（第四版）. 西安电子科技大学出版社.

[2] Pan J, Tompkins W J. A real-time QRS detection algorithm. IEEE Transactions on Biomedical Engineering, 1985, BME-32(3): 230-236.

[3] Oppenheim A V, Schafer R W. Discrete-Time Signal Processing. 3rd ed. Pearson, 2010.

[4] Mallat S. A theory for multiresolution signal decomposition: the wavelet representation. IEEE Transactions on Pattern Analysis and Machine Intelligence, 1989, 11(7): 674-693.

[5] MathWorks. Signal Processing Toolbox User's Guide. MathWorks Documentation.

[6] MathWorks. Wavelet Toolbox User's Guide. MathWorks Documentation.

[7] Goldberger A L, Amaral L A N, Glass L, et al. PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals. Circulation, 2000, 101(23): e215-e220.
