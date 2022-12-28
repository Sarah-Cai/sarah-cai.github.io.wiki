## Paddle OCR快速开始
参考文档: [link](https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.6/doc/doc_ch/quickstart.md)    
查看 CUDA 版本：`cat /usr/local/cuda/version.txt`
查看CUDNN 版本: `cat /usr/local/cuda/include/cudnn_version.h | grep CUDNN_MAJOR -A 2  `
I run it on paddlepaddle-gpu==2.3.0, cuda: 10.2, cudnn 7.6. May be you can try this environment.

## 安装
### 安装PaddlePaddle
**安装命令:** `python3 -m pip install paddlepaddle-gpu -i https://mirror.baidu.com/pypi/simple`     
**遇到问题:**
> (caiyu_env) zhangdan:caiyu_env$ python -m pip install paddlepaddle-gpu -i https://mirror.baidu.com/pypi/simple
> Looking in indexes: https://mirror.baidu.com/pypi/simple
> WARNING: Retrying (Retry(total=4, connect=None, read=None, redirect=None, status=None)) after connection broken by 'SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1125)'))': /pypi/simple/paddlepaddle-gpu/
> WARNING: Retrying (Retry(total=3, connect=None, read=None, redirect=None, status=None)) after connection broken by 'SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1125)'))': /pypi/simple/paddlepaddle-gpu/
> WARNING: Retrying (Retry(total=2, connect=None, read=None, redirect=None, status=None)) after connection broken by 'SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1125)'))': /pypi/simple/paddlepaddle-gpu/
> WARNING: Retrying (Retry(total=1, connect=None, read=None, redirect=None, status=None)) after connection broken by 'SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1125)'))': /pypi/simple/paddlepaddle-gpu/
> WARNING: Retrying (Retry(total=0, connect=None, read=None, redirect=None, status=None)) after connection broken by 'SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1125)'))': /pypi/simple/paddlepaddle-gpu/
> Could not fetch URL https://mirror.baidu.com/pypi/simple/paddlepaddle-gpu/: There was a problem confirming the ssl certificate: HTTPSConnectionPool(host='mirror.baidu.com', port=443): Max retries exceeded with url: /pypi/simple/paddlepaddle-gpu/ (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1125)'))) - skipping
> ERROR: Could not find a version that satisfies the requirement paddlepaddle-gpu (from versions: none)
> ERROR: No matching distribution found for paddlepaddle-gpu 
  
**原因分析**: https://mirror.baidu.com/pypi/simple 网站被公司屏蔽   
**解决办法**: `pip install paddlepaddle-gpu` 

### 安装PaddleOCR whl包 
**安装命令:** `pip install "paddleocr>=2.0.1"` # 推荐使用2.0.1+版本   
安装paddleocr后可以在任何目录下调用paddleocr 命令。 

## 便捷使用
### 命令行使用.
下载PaddleOCR测试图片: PaddleOCR提供了一系列测试图片，点击[这里](https://paddleocr.bj.bcebos.com/dygraph_v2.1/ppocr_img.zip)下载并解压，然后在终端中切换到相应目录   
**下载命令**:`curl https://paddleocr.bj.bcebos.com/dygraph_v2.1/ppocr_img.zip -o ppocr_img.zip`  
**解压命令:** `unzip ppocr_img.zip`     
**检测+方向分类器+识别全流程**：--use_angle_cls true设置使用方向分类器识别180度旋转文字，--use_gpu false设置不使用GPU    
`paddleocr --image_dir ./imgs/11.jpg --use_angle_cls true --use_gpu false`  
**遇到问题: **  
> /home/zhangdan/caiyu/caiyu_env/lib64/python3.8/site-packages/skimage/util/dtype.py:27: DeprecationWarning: `np.bool8` is a deprecated alias for `np.bool_`.  (Deprecated NumPy 1.24)
>   np.bool8: (False, True),
> [2022/12/27 21:50:47] ppocr DEBUG: Namespace(alpha=1.0, benchmark=False, beta=1.0, cls_batch_num=6, cls_image_shape='3, 48, 192', cls_model_dir='/home/zhangdan/.paddleocr/whl/cls/ch_ppocr_mobile_v2.0_cls_infer', cls_thresh=0.9, cpu_threads=10, crop_res_save_dir='./output', det=True, det_algorithm='DB', det_box_type='quad', det_db_box_thresh=0.6, det_db_score_mode='fast', det_db_thresh=0.3, det_db_unclip_ratio=1.5, det_east_cover_thresh=0.1, det_east_nms_thresh=0.2, det_east_score_thresh=0.8, det_limit_side_len=960, det_limit_type='max', det_model_dir='/home/zhangdan/.paddleocr/whl/det/ch/ch_PP-OCRv3_det_infer', det_pse_box_thresh=0.85, det_pse_min_area=16, det_pse_scale=1, det_pse_thresh=0, det_sast_nms_thresh=0.2, det_sast_score_thresh=0.5, draw_img_save_dir='./inference_results', drop_score=0.5, e2e_algorithm='PGNet', e2e_char_dict_path='./ppocr/utils/ic15_dict.txt', e2e_limit_side_len=768, e2e_limit_type='max', e2e_model_dir=None, e2e_pgnet_mode='fast', e2e_pgnet_score_thresh=0.5, e2e_pgnet_valid_set='totaltext', enable_mkldnn=False, fourier_degree=5, gpu_mem=500, help='==SUPPRESS==', image_dir='./imgs/11.jpg', image_orientation=False, ir_optim=True, kie_algorithm='LayoutXLM', label_list=['0', '180'], lang='ch', layout=True, layout_dict_path=None, layout_model_dir=None, layout_nms_threshold=0.5, layout_score_threshold=0.5, max_batch_size=10, max_text_length=25, merge_no_span_structure=True, min_subgraph_size=15, mode='structure', ocr=True, ocr_order_method=None, ocr_version='PP-OCRv3', output='./output', page_num=0, precision='fp32', process_id=0, re_model_dir=None, rec=True, rec_algorithm='SVTR_LCNet', rec_batch_num=6, rec_char_dict_path='/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/ppocr/utils/ppocr_keys_v1.txt', rec_image_inverse=True, rec_image_shape='3, 48, 320', rec_model_dir='/home/zhangdan/.paddleocr/whl/rec/ch/ch_PP-OCRv3_rec_infer', recovery=False, save_crop_res=False, save_log_path='./log_output/', scales=[8, 16, 32], ser_dict_path='../train_data/XFUND/class_list_xfun.txt', ser_model_dir=None, show_log=True, sr_batch_num=1, sr_image_shape='3, 32, 128', sr_model_dir=None, structure_version='PP-StructureV2', table=True, table_algorithm='TableAttn', table_char_dict_path=None, table_max_len=488, table_model_dir=None, total_process_num=1, type='ocr', use_angle_cls=True, use_dilation=False, use_gpu=True, use_mp=False, use_npu=False, use_onnx=False, use_pdf2docx_api=False, use_pdserving=False, use_space_char=True, use_tensorrt=False, use_visual_backbone=True, use_xpu=False, vis_font_path='./doc/fonts/simfang.ttf', warmup=False)
> [2022/12/27 21:50:50] ppocr INFO: **********./imgs/11.jpg**********


> --------------------------------------
> C++ Traceback (most recent call last):
> --------------------------------------
> No stack trace in paddle, may be caused by external reasons.

> ----------------------
> Error Message Summary:
> ----------------------
> FatalError: `Segmentation fault` is detected by the operating system.
>   [TimeInfo: *** Aborted at 1672213850 (unix time) try "date -d @1672213850" if you are using GNU date ***]
>   [SignalInfo: *** SIGSEGV (@0x0) received by PID 2120181 (TID 0x7f93cbbfa100) from PID 0 ***]

> Segmentation fault (core dumped)

**原因分析**:是因为CUDA版本和paddlepaddle不匹配  
**解决办法1**: 没有解决问题 
`pip uninstall paddlepaddle-gpu`  
`pip install paddlepaddle-gpu==2.3.0`   
**解决办法2**: 没有完全解决问题. 新问题如下
`pip install paddlepaddle-gpu==2.3.1.post112 -f https://www.paddlepaddle.org.cn/whl/linux/mkl/avx/stable.html`
> /home/zhangdan/caiyu/caiyu_env/lib64/python3.8/site-packages/skimage/util/dtype.py:27: DeprecationWarning: `np.bool8` is a deprecated alias for `np.bool_`.  (Deprecated NumPy 1.24)
>   np.bool8: (False, True),
> [2022/12/27 22:20:22] ppocr DEBUG: Namespace(alpha=1.0, benchmark=False, beta=1.0, cls_batch_num=6, cls_image_shape='3, 48, 192', cls_model_dir='/home/zhangdan/.paddleocr/whl/cls/ch_ppocr_mobile_v2.0_cls_infer', cls_thresh=0.9, cpu_threads=10, crop_res_save_dir='./output', det=True, det_algorithm='DB', det_box_type='quad', det_db_box_thresh=0.6, det_db_score_mode='fast', det_db_thresh=0.3, det_db_unclip_ratio=1.5, det_east_cover_thresh=0.1, det_east_nms_thresh=0.2, det_east_score_thresh=0.8, det_limit_side_len=960, det_limit_type='max', det_model_dir='/home/zhangdan/.paddleocr/whl/det/ch/ch_PP-OCRv3_det_infer', det_pse_box_thresh=0.85, det_pse_min_area=16, det_pse_scale=1, det_pse_thresh=0, det_sast_nms_thresh=0.2, det_sast_score_thresh=0.5, draw_img_save_dir='./inference_results', drop_score=0.5, e2e_algorithm='PGNet', e2e_char_dict_path='./ppocr/utils/ic15_dict.txt', e2e_limit_side_len=768, e2e_limit_type='max', e2e_model_dir=None, e2e_pgnet_mode='fast', e2e_pgnet_score_thresh=0.5, e2e_pgnet_valid_set='totaltext', enable_mkldnn=False, fourier_degree=5, gpu_mem=500, help='==SUPPRESS==', image_dir='./imgs/11.jpg', image_orientation=False, ir_optim=True, kie_algorithm='LayoutXLM', label_list=['0', '180'], lang='ch', layout=True, layout_dict_path=None, layout_model_dir=None, layout_nms_threshold=0.5, layout_score_threshold=0.5, max_batch_size=10, max_text_length=25, merge_no_span_structure=True, min_subgraph_size=15, mode='structure', ocr=True, ocr_order_method=None, ocr_version='PP-OCRv3', output='./output', page_num=0, precision='fp32', process_id=0, re_model_dir=None, rec=True, rec_algorithm='SVTR_LCNet', rec_batch_num=6, rec_char_dict_path='/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/ppocr/utils/ppocr_keys_v1.txt', rec_image_inverse=True, rec_image_shape='3, 48, 320', rec_model_dir='/home/zhangdan/.paddleocr/whl/rec/ch/ch_PP-OCRv3_rec_infer', recovery=False, save_crop_res=False, save_log_path='./log_output/', scales=[8, 16, 32], ser_dict_path='../train_data/XFUND/class_list_xfun.txt', ser_model_dir=None, show_log=True, sr_batch_num=1, sr_image_shape='3, 32, 128', sr_model_dir=None, structure_version='PP-StructureV2', table=True, table_algorithm='TableAttn', table_char_dict_path=None, table_max_len=488, table_model_dir=None, total_process_num=1, type='ocr', use_angle_cls=True, use_dilation=False, use_gpu=True, use_mp=False, use_npu=False, use_onnx=False, use_pdf2docx_api=False, use_pdserving=False, use_space_char=True, use_tensorrt=False, use_visual_backbone=True, use_xpu=False, vis_font_path='./doc/fonts/simfang.ttf', warmup=False)
> [2022/12/27 22:20:24] ppocr INFO: **********./imgs/11.jpg**********
> Traceback (most recent call last):
>   File "/home/zhangdan/caiyu/caiyu_env/bin/paddleocr", line 8, in <module>
>     sys.exit(main())
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/paddleocr.py", line 673, in main
>     result = engine.ocr(img_path,
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/paddleocr.py", line 555, in ocr
>     dt_boxes, rec_res, _ = self.__call__(img, cls)
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/tools/infer/predict_system.py", line 71, in __call__
>     dt_boxes, elapse = self.text_detector(img)
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/tools/infer/predict_det.py", line 271, in __call__
>     post_result = self.postprocess_op(preds, shape_list)
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/ppocr/postprocess/db_postprocess.py", line 240, in __call__
>     boxes, scores = self.boxes_from_bitmap(pred[batch_index], mask,
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/ppocr/postprocess/db_postprocess.py", line 131, in boxes_from_bitmap
>     score = self.box_score_fast(pred, points.reshape(-1, 2))
>   File "/home/zhangdan/caiyu/caiyu_env/lib/python3.8/site-packages/paddleocr/ppocr/postprocess/db_postprocess.py", line 188, in box_score_fast
>     xmin = np.clip(np.floor(box[:, 0].min()).astype(np.int), 0, w - 1)
>   File "/home/zhangdan/caiyu/caiyu_env/lib64/python3.8/site-packages/numpy/__init__.py", line 284, in __getattr__
>     raise AttributeError("module {!r} has no attribute "
> AttributeError: module 'numpy' has no attribute 'int'   

**问题分析:** 主要原因，是[numpy](https://so.csdn.net/so/search?q=numpy&spm=1001.2101.3001.7020)的版本不合适，卸载以后，重新安装一下，就可以了   
执行完一下两句, 还是相同错误 AttributeError: module 'numpy' has no attribute 'int'   
`pip uninstall numpy `   
`pip install -U numpy `  

**临时解决方案**: 把paddlepaddle 换成cpu版本   
paddlepaddle-gpu      2.3.1.post112 (不work, 推测是与python版本不兼容)   
paddlepaddle          2.4.1 (临时方案)   
 
此外，paddleocr也支持输入pdf文件，并且可以通过指定参数page_num来控制推理前面几页，默认为0，表示推理所有页。   
`paddleocr --image_dir ./xxx.pdf --use_angle_cls true --use_gpu false --page_num 2`    

单独使用检测：设置--rec为false    
`paddleocr --image_dir ./imgs/11.jpg --rec false`    

结果是一个list，每个item只包含文本框    
`[[27.0, 459.0], [136.0, 459.0], [136.0, 479.0], [27.0, 479.0]]`
`[[28.0, 429.0], [372.0, 429.0], [372.0, 445.0], [28.0, 445.0]]`
`......`

单独使用识别：设置--det为false     
`paddleocr --image_dir ./imgs_words/ch/word_1.jpg --det false`    

结果是一个list，每个item只包含识别结果和识别置信度     
`['韩国小馆', 0.994467]`   

如需新增自己训练的模型，可以在[paddleocr](https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.6/paddleocr.py)中增加模型链接和字段，重新编译即可。   
更多whl包使用可参考[whl包文档](https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.6/doc/doc_ch/whl.md)    

### 多语言模型
PaddleOCR目前支持80个语种，可以通过修改--lang参数进行切换，对于英文模型，指定--lang=en   
`paddleocr --image_dir ./imgs_en/254.jpg --lang=en`   

## Python脚本使用
### 中英文与多语言使用
通过Python脚本使用PaddleOCR whl包，whl包会自动下载ppocr轻量级模型作为默认模型。    
* 检测+方向分类器+识别全流程

```python
from paddleocr import PaddleOCR, draw_ocr

# Paddleocr目前支持的多语言语种可以通过修改lang参数进行切换
# 例如`ch`, `en`, `fr`, `german`, `korean`, `japan`
ocr = PaddleOCR(use_angle_cls=True, lang="ch")  # need to run only once to download and load model into memory
img_path = './imgs/11.jpg'
result = ocr.ocr(img_path, cls=True)
for idx in range(len(result)):
    res = result[idx]
    for line in res:
        print(line)

# 显示结果
# 如果本地没有simfang.ttf，可以在doc/fonts目录下下载
from PIL import Image
result = result[0]
image = Image.open(img_path).convert('RGB')
boxes = [line[0] for line in result]
txts = [line[1][0] for line in result]
scores = [line[1][1] for line in result]
im_show = draw_ocr(image, boxes, txts, scores, font_path='doc/fonts/simfang.ttf')
im_show = Image.fromarray(im_show)
im_show.save('result.jpg')
```

结果是一个list，每个item包含了文本框，文字和识别置信度

```bash
[[[28.0, 37.0], [302.0, 39.0], [302.0, 72.0], [27.0, 70.0]], ('纯臻营养护发素', 0.9658738374710083)]
......
```


如果输入是PDF文件，那么可以参考下面代码进行可视化

```python
from paddleocr import PaddleOCR, draw_ocr

# Paddleocr目前支持的多语言语种可以通过修改lang参数进行切换
# 例如`ch`, `en`, `fr`, `german`, `korean`, `japan`
ocr = PaddleOCR(use_angle_cls=True, lang="ch"， page_num=2)  # need to run only once to download and load model into memory
img_path = './xxx.pdf'
result = ocr.ocr(img_path, cls=True)
for idx in range(len(result)):
    res = result[idx]
    for line in res:
        print(line)

# 显示结果
import fitz
from PIL import Image
import cv2
import numpy as np
imgs = []
with fitz.open(img_path) as pdf:
    for pg in range(0, pdf.pageCount):
        page = pdf[pg]
        mat = fitz.Matrix(2, 2)
        pm = page.getPixmap(matrix=mat, alpha=False)
        # if width or height > 2000 pixels, don't enlarge the image
        if pm.width > 2000 or pm.height > 2000:
            pm = page.getPixmap(matrix=fitz.Matrix(1, 1), alpha=False)

        img = Image.frombytes("RGB", [pm.width, pm.height], pm.samples)
        img = cv2.cvtColor(np.array(img), cv2.COLOR_RGB2BGR)
        imgs.append(img)
for idx in range(len(result)):
    res = result[idx]
    image = imgs[idx]
    boxes = [line[0] for line in res]
    txts = [line[1][0] for line in res]
    scores = [line[1][1] for line in res]
    im_show = draw_ocr(image, boxes, txts, scores, font_path='doc/fonts/simfang.ttf')
    im_show = Image.fromarray(im_show)
    im_show.save('result_page_{}.jpg'.format(idx))
```

## 小结

通过本节内容，相信您已经熟练掌握PaddleOCR whl包的使用方法并获得了初步效果。

PaddleOCR是一套丰富领先实用的OCR工具库，打通数据、模型训练、压缩和推理部署全流程，您可以参考[文档教程](https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.6/README_ch.md#%E6%96%87%E6%A1%A3%E6%95%99%E7%A8%8B)，正式开启PaddleOCR的应用之旅。