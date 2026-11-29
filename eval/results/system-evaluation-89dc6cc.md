# 课程测试结果

这是后来的一次运行，写在本文件和 `system-evaluation-89dc6cc.json`。不替换 `system-evaluation.json`，也不改第一次的 0/16。流水线提交 `89dc6cc259fc2db5c99e90f1289a4edc1b29badd`。

这次数字只来自 `eval/evaluate.py` 对冻结清单里 validation 和 final_test 的一次 `pipeline.run`。
夹具分数和提交仓库的 8 张合成样本没有用在这里。号码归一化后为空的标注不参与逐字和整牌。

- 流水线：`/tmp/plate-pipeline-89dc6cc/pipeline.py`


- 划分：validation, final_test
- IoU 阈值：0.5
- 图像 17，调用错误 0
- 标注车牌 19，预测车牌 20

## 指标

| 指标 | 结果 |
| --- | --- |
| 车牌是否存在 | 14/17（0.823529） |
| 定位精确率 | 15/20（0.750000） |
| 定位召回率 | 15/19（0.789474） |
| 颜色 | 14/15（0.933333） |
| 字符数量 | 15/15（1.000000） |
| 逐字（定位命中后） | 108/108（1.000000） |
| 逐字（端到端） | 108/115（0.939130） |
| 整牌（定位命中后） | 15/15（1.000000） |
| 整牌（端到端） | 15/16（0.937500） |
| 运行时间 | 17 张，总和 3.967986 秒，平均 0.233411 秒，中位数 0.149408 秒，p95 1.179674 秒 |

## 逐图

| 划分 | 图像 | 有牌 | 预测块数 | TP/FP/FN | 标注号码 | 预测号码 | 耗时（秒） |
| --- | --- | --- | --- | --- | --- | --- | --- |
| validation | val_ccpd_0 | 有 | 2 | 1/1/0 | 皖A195K9 | 皖A195K9 | 1.179674 |
| validation | val_diplomatic | 有 | 0 | 0/0/1 | 127002使 | 未配上 | 0.076891 |
| validation | val_yellow_bike | 有 | 1 | 1/0/0 | 京东城0003934 | 京东城0003934 | 0.069293 |
| validation | val_green_shanghai | 有 | 2 | 1/1/0 | 沪AF22933 | 沪AF22933 | 0.308015 |
| validation | val_multi_hk | 有 | 3 | 3/0/1 | 粤ZC839澳<br>MJ2882<br>ZM1433<br>（空，不参与识别率） | 粤ZC839澳<br>MJ2882<br>ZM1433<br>未配上 | 0.598427 |
| validation | val_military_glare | 有 | 2 | 1/1/0 | VA01940 | VA01940 | 0.336536 |
| validation | val_blur_california | 有 | 0 | 0/0/1 | （空，不参与识别率） | 未配上 | 0.002536 |
| validation | val_empty_aerial | 无 | 1 | 0/1/0 | 无 | 无 | 0.149408 |
| final_test | fin_ccpd_1 | 有 | 1 | 1/0/0 | 皖AUJ299 | 皖AUJ299 | 0.094648 |
| final_test | fin_ccpd_4 | 有 | 1 | 1/0/0 | 皖A256R2 | 皖A256R2 | 0.106595 |
| final_test | fin_green_rickshaw | 有 | 1 | 1/0/0 | 西城0414 | 西城0414 | 0.183020 |
| final_test | fin_yellow_shaanxi | 有 | 1 | 1/0/0 | 陕AA9087 | 陕AA9087 | 0.120355 |
| final_test | fin_military_hg | 有 | 1 | 1/0/0 | HG05015 | HG05015 | 0.136698 |
| final_test | fin_diplomatic | 有 | 1 | 1/0/0 | 使132003 | 使132003 | 0.169595 |
| final_test | fin_green_large | 有 | 2 | 2/0/0 | 粤B12345D<br>粤B12345F | 粤B12345D<br>粤B12345F | 0.161703 |
| final_test | fin_blur_motorcycle | 有 | 1 | 0/1/1 | （空，不参与识别率） | 未配上 | 0.207870 |
| final_test | fin_empty_lot | 无 | 0 | 0/0/0 | 无 | 无 | 0.066722 |

## 失败

号码为空的牌不会出现在逐字或整牌行里。模块只在输出字段写明阶段时填写。

| 图像 | 项目 | 期望 | 实际 | 模块 | 依据 |
| --- | --- | --- | --- | --- | --- |
| val_ccpd_0 | 定位误检 | 无对应标注框 | {"x": 76, "y": 0, "w": 156, "h": 79} | 检测 | source=a_module |
| val_diplomatic | 车牌是否存在 | True | False | 检测 | 未检测到车牌 |
| val_diplomatic | 定位 | {"x": 400, "y": 340, "w": 560, "h": 210} | 未配上 | 检测 | 未检测到车牌 |
| val_diplomatic | 整牌（端到端） | 127002使 |  | 检测 | 没有配上的预测框，端到端整牌算错；不进入定位命中后的识别率。 未检测到车牌 |
| val_green_shanghai | 定位误检 | 无对应标注框 | {"x": 1248, "y": 442, "w": 152, "h": 95} | 检测 | source=a_module |
| val_multi_hk | 颜色 | white | black | 颜色（B） | color=black |
| val_multi_hk | 定位 | {"x": 1260, "y": 455, "w": 140, "h": 100} | 未配上 |  |  |
| val_military_glare | 定位误检 | 无对应标注框 | {"x": 951, "y": 0, "w": 449, "h": 110} | 检测 | source=a_module |
| val_blur_california | 车牌是否存在 | True | False | 检测 | 未检测到车牌 |
| val_blur_california | 定位 | {"x": 0, "y": 0, "w": 327, "h": 75} | 未配上 | 检测 | 未检测到车牌 |
| val_empty_aerial | 车牌是否存在 | False | True | 检测 | source=a_module |
| val_empty_aerial | 定位误检 | 无对应标注框 | {"x": 0, "y": 0, "w": 142, "h": 43} | 检测 | source=a_module |
| fin_blur_motorcycle | 定位 | {"x": 70, "y": 720, "w": 130, "h": 100} | 未配上 |  |  |
| fin_blur_motorcycle | 定位误检 | 无对应标注框 | {"x": 238, "y": 404, "w": 95, "h": 35} | 检测 | source=a_module |
