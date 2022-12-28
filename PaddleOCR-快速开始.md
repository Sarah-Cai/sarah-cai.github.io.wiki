1. 先查看 CUDA 版本：`cat /usr/local/cuda/version.txt`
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

**解决办法**: `pip install paddlepaddle-gpu` https://mirror.baidu.com/pypi/simple 网站被公司屏蔽

### 安装PaddleOCR whl包
**安装命令:** `pip install "paddleocr>=2.0.1"` # 推荐使用2.0.1+版本

### 下载PaddleOCR测试图片
**下载命令**:`curl https://paddleocr.bj.bcebos.com/dygraph_v2.1/ppocr_img.zip -o ppocr_img.zip`  
**解压命令:** `unzip ppocr_img.zip`


