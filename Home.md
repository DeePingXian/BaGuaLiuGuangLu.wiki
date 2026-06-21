# 製作教學
這裡介紹v1版本下單零件代工&組裝的方法，此版本不會量產，會以v2版本為主  
為節省成本，大部分項目都將預設從中國大陸採購，並會附加說明在臺灣如何處理，若有熟悉的門路也可按自己的方法來  
v2版本目前仍在設計中，將降低電路板成本，但外殼成本會稍微增加，以增強結構強度  

## 免責聲明
本教學內容僅為參考性質，旨在分享本專案之製作流程與技術細節，本專案並無任何專業或法規標準之正式認證，使用者應自行評估並承擔所有製作、操作及使用過程中可能產生之風險與責任。本專案及其貢獻者不對任何因依循本教學而導致的人身傷害、財物損失或其他任何形式之直接、間接、附帶或衍生損害承擔任何法律責任或賠償義務。若您對本教學內容有任何疑慮，請務必在專業人士指導下進行，並遵循當地相關法規與安全規範。

## 此方案的製作成本
依本製作方法，以2025/07時價計算一台v1八卦流光爐所需成本，價格受採購店家和匯率影響，僅供參考
<table>
<tr><td align="center">品項</td><td align="center">數量</td><td align="center">價格</td><td align="center">幣種</td><td align="center">製作一台所需數量</td><td align="center">備註</td></tr>
<tr><td align="center">SLA 3D列印外殼</td><td align="center">1組</td><td align="center">80.62物品+5.5運費</td><td align="center">CNY</td><td align="center">1組</td><td align="center">運費為運至大陸集運倉庫的費用</td></tr>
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

### v1
1. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E9%9B%BB%E8%B7%AF%E6%9D%BF">電路板</a>
2. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E5%A4%96%E6%AE%BC">外殼</a>
3. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E6%9C%A8%E7%B4%8B%E5%A1%97%E8%A3%9D%E7%A4%BA%E7%AF%84%E6%95%99%E5%AD%B8">木紋塗裝示範</a>
4. <a href="https://github.com/DeePingXian/BaGuaLiuGuangLu/wiki/%E7%B5%84%E8%A3%9D">組裝</a>

### v2

## Q&A
Q：為何選擇Raspberry Pi Pico 2 W，而不是較便宜之ESP32？  
A：整體程式是在ESP32-C6上開發完成的，不過ESP32版本較混亂，燒錄韌體也較麻煩，考慮到推廣的便利性，後續改為RPi Pico 2 W。  
&nbsp;&nbsp;&emsp;RPi Pico還搭載開關電源(RT6154A)，轉換效率、輸出功率都較市面ESP32開發版慣用之LDO高，不過成本較高。  
&nbsp;&nbsp;&emsp;使用RPi Pico 2 W也因本人無法處理上面那個RM2無線模組(CYW43439)，無法將開發板整合進電路板節省空間、成本。  
&nbsp;&nbsp;&emsp;考慮到目前v1方案成本較高，v2版本將使用ESP32

Q：考慮加入快充協定支援嗎？  
A：是的，v2將加入20W PD快充  

Q：像其他八卦爐專案一樣做可開闔的結構？  
A：本人不懂機械結構設計，力有未逮。  

Q：可以發射Master Spark！！！嗎？  
~~A：請找森近霖之助或Tony Stark處理~~  
A：增加強光手電筒和透明扇葉投影功能，會大幅增加專案複雜度，暫時無此方面的規劃。  

Q：有無量產規劃？是否能直接在通販買到成品？  
A：為降低成本，本產品高度依賴製作者自己組裝、打螺絲來製作，無法全面交給外面廠商代工，故本人一直沒有足夠的時間處理，也沒有相關上市時程規劃。  
&nbsp;&nbsp;&emsp;比較可行的方式是組同人社團處理，但原有的團隊已實名公開，無法以DPX的名義活動，故還需重組一個團隊。

## 目前v2版本的規劃
- 電路設計軟體改為方便其他人使用的KiCAD 10，取代本人慣用的Cadence Allegro/OrCAD
- Raspberry Pi Pico 2 W以較低成本的ESP32-C6取代，並直接焊在電路板上，不再需要安裝極難購買的SMT插座
- IP5310 PMIC改為IP5356，以增加PD快充功能
- 取消充放電功率、電池電壓檢測功能，以降低成本、電路複雜度，加快設計、生產速度
- 頂面發光區域增加可拆卸的隔板，實現分區發光效果
- 提供兩種中框，可用於遮擋OLED螢幕、ARGB燈條插座
- 盡量以卡榫取代黏膠加工
- 將來若有量產規劃，將以此v2版本為主

本專案為開源形式，歡迎各位自己上手實作、分享。如果能提供更多設計、製造的方案出來一起討論就再好不過了。  
謝謝捧場！  

<p align="right"><a href="https://www.facebook.com/DeePingXian">DPX</a></p>