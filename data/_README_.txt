# `data`目录说明

本目录存放课程设计需要的测试数据文件。

## 主要子目录和文件说明

- `sound-48KHz.wav`
  - 采样率48KHz，单声道，无压缩，数据类型int16。

-`Sound-8kHz-FIR.wav`
  -采用FIR滤波器方法减采样至8kHz的输出音频

-`Sound-8kHz-IIR.wav`
  -采用IIR滤波器方法减采样至8kHz的输出音频

-`Sound-8kHz-NN.wav`
  -采用最近邻抽取（NN）方法减采样至8kHz的输出音频

-`Sound-8kHz-LI.wav`
  -采用线性插值抽取（LI）方法减采样至8kHz的输出音频