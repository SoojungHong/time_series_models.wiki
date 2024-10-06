### time series forecasting

우선, time series forecasting에서는 practical하게 널리 잘하는 모델이 잘 없고, 
데이터의 특색에 맞춰 모델을 선택하는 것이 성능에 큰 영향을 끼치기 때문에, 도메인 특성에 따라 추천해드릴 수 있는 모델이 달라질 것 같습니다. 
서로 다른 trade volume 간의 관계성이 명확하다면, iTransformer나 Crossformer 모델을 사용하시는 것을 추천 드립니다. 

만약 변수간의 관계성이 약하거나 위의 iTransformer 모델의 성능이 좋지 않다면, PatchTST나 TimeMixer 모델을 사용해보시는 것을 추천 드리고 싶습니다. 
또한, 만약 주기성이 강하게 나타나는 데이터라면, FITS (https://github.com/VEWOXIC/FITS)와 DLinear 모델도 성능이 좋아 사용해보시는 것을 추천 드리고 싶습니다.
이번 ICML 24에서 발표된 여러 time series foundation 모델들도 있지만, 해당 모델들은 앞서 추천드린 모델들보다 gpu 리소스가 많이 필요하고 practical하게 성능이 떨어질 때가 있어 위의 모델들을 우선 추천 드리고 싶습니다.

그리고 [TS-library](https://github.com/thuml/Time-Series-Library) (https://github.com/thuml/Time-Series-Library)에 말씀드린 모델들을 포함한 (FITS는 포함되어있지 않아 링크를 따로 추가하였습니다) 
최신 time series forecasting 모델들을 쉽게 사용할 수 있도록 정리되어 있습니다.

### Time Series Library 

https://github.com/thuml/Time-Series-Library/tree/main


### SAMformer 

https://github.com/romilbert/samformer/blob/main/run.py


### FITS 
https://github.com/VEWOXIC/FITS