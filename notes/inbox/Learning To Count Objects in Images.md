牛津大學視覺幾何組（VGG）的 Victor Lempitsky 與 Andrew Zisserman 於 2010 年 NIPS 發表的經典論文

**傳統方法的瓶頸。** 過去的計數方法多半依賴「先偵測再計數（Counting-by-Detection）」或「直接回歸總數（Counting-by-Regression）」。

但在高密度、嚴重遮蔽（Occlusion）或物件極小的場景中，單一物件的邊界框（Bounding Box）極難標註與偵測；而直接回歸整張圖的總數，則會遺失物件在畫面中的空間分佈資訊。

**輕量化標註（Dot Annotation）。** 訓練資料只需在每個目標物件上「點一個點」即可，大幅降低了標註成本。