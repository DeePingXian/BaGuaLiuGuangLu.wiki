# 製作教學
這裡介紹下單零件代工&組裝的方法  
為節省成本，大部分項目都將預設從中國大陸採購，並會附加說明在臺灣如何處理，若有熟悉的門路也可按自己的方法來  

## 免責聲明
本教學內容僅為參考性質，旨在分享本專案之製作流程與技術細節，本專案並無任何專業或法規標準之正式認證，使用者應自行評估並承擔所有製作、操作及使用過程中可能產生之風險與責任。本專案及其貢獻者不對任何因依循本教學而導致的人身傷害、財物損失或其他任何形式之直接、間接、附帶或衍生損害承擔任何法律責任或賠償義務。若您對本教學內容有任何疑慮，請務必在專業人士指導下進行，並遵循當地相關法規與安全規範。

## 此方案的製作成本
依本製作方法，計算一台八卦流光爐所需成本，價格受採購店家和匯率影響，僅供參考
<table>
<tr><td align="center">品項</td><td align="center">數量</td><td align="center">價格</td><td align="center">幣種</td><td align="center">製作一台所需數量</td><td align="center">備註</td></tr>
<tr><td align="center">3D列印外殼</td><td align="center">1組</td><td align="center">80.62物品+5.5運費</td><td align="center">CNY</td><td align="center">1組</td><td align="center">運費為運至大陸集運倉庫的費用</td></tr>
<tr><td align="center">電路板+精簡方案打件</td><td align="center">5組</td><td align="center">29.42物品+5.91運費</td><td align="center">USD</td><td align="center">1組</td><td align="center">運費為運至臺灣的費用</td></tr>
<tr><td align="center">Raspberry Pi Pico 2 W</td><td align="center">1台</td><td align="center">51</td><td align="center">CNY</td><td align="center">1台</td><td align="center"></td></tr>
<tr><td align="center">NCR18650GA 18650電池</td><td align="center">2顆</td><td align="center">38</td><td align="center">CNY</td><td align="center">2顆</td><td align="center">用別的18650/只裝一顆也行，但電容量將較低</td></tr>
<tr><td align="center">INA226 IC+18650*2電池盒</td><td align="center">各1個</td><td align="center">4.7</td><td align="center">CNY</td><td align="center">1組</td><td align="center"></td></tr>
<tr><td align="center">0.96吋 I2C SSD1306 OLED螢幕模組</td><td align="center">1個</td><td align="center">9.9</td><td align="center">CNY</td><td align="center">1個</td><td align="center"></td></tr>
<tr><td align="center">ARGB 90度母座（MF254R-11-04N2-0970）</td><td align="center">31個</td><td align="center">38.51</td><td align="center">CNY</td><td align="center">1個</td><td align="center">立創商城限制一單最低購買31個<br>非必要，若不需外接ARGB燈條可省略</td></tr>
<tr><td align="center">其他需自行安裝之電子零件</td><td align="center">10組</td><td align="center">92.25物品+8運費</td><td align="center">CNY</td><td align="center">1組</td><td align="center">運費為運至大陸集運倉庫的費用<br>個別元件有最低購買數量，需要購買超過10組的量</td></tr>
<tr><td align="center">第三方集運回臺灣費用</td><td align="center">1趟</td><td align="center">172</td><td align="center">TWD</td><td align="center">1趟</td><td align="center">以巧巧郎經濟型海運宅配估算</td></tr>
<tr><td align="center" colspan="2">一台八卦爐的成本</td><td align="center">約1100</td><td align="center">TWD</td><td align="center"></td><td align="center">以CNY4.15、USD30.0匯率計算<br>假設為自行組裝，不含人工費</td></tr>
</table>

## 章節

1. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E9%9B%BB%E8%B7%AF%E6%9D%BF">電路板</a>
2. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E5%A4%96%E6%AE%BC">外殼</a>
3. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E6%9C%A8%E7%B4%8B%E5%A1%97%E8%A3%9D%E7%A4%BA%E7%AF%84%E6%95%99%E5%AD%B8">木紋塗裝示範</a>
4. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E7%B5%84%E8%A3%9D">組裝</a>

## Q&A
Q：為何選擇Raspberry Pi Pico 2 W，而不是較便宜之ESP32？  
A：整體程式是在ESP32-C6上開發完成的，不過ESP32版本較混亂，燒錄韌體也較麻煩，考慮到推廣的便利性，後續改為RPi Pico 2 W。  
&nbsp;&nbsp;&emsp;RPi Pico還搭載開關電源(RT6154A)，轉換效率、輸出功率都較ESP32慣用之LDO高，不過成本較高。  
&nbsp;&nbsp;&emsp;使用RPi Pico 2 W也因本人無法處理上面那個RM2無線模組(CYW43439)，無法將開發板整合進電路板節省空間、成本。

Q：考慮加入快充協定支援嗎？  
A：加入QC、PD等快充功能會增加電路複雜性、零件成本，故目前僅維持基本的5V輸入輸出。

Q：考慮增加溫度計等常用感測功能嗎？  
A：這裝置本體會發熱影響感應器精準度，目前無此計畫，不過如果有其他方案歡迎提出來討論。  

Q：像其他八卦爐專案一樣做可開闔的結構？  
A：本人不懂機械結構設計，力有未逮。

Q：可以發射Master Spark！！！嗎？  
A：請找森近霖之助或Tony Stark處理

## 目前問題
- 結構脆弱，經不起碰撞、擠壓
- BadApple動畫因為編譯問題，特定幾個畫面會糊掉顯示不出來

## 沒啥機會處理的待辦事項
- 將外殼頂面和上段合併，加強結構強度、降低組合難度（不過會增加自行塗裝的難度）
- 增加程式、外殼塗裝簡介

<p align="right"><a href="https://www.facebook.com/DeePingXian">地平線 DeePingXian</a></p>