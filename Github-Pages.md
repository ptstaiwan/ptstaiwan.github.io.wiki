用途 : 將靜態網頁上傳至Github , 網站立即上線<br/>

教學 : https://blog.hanklu.tw/post/github-page-custom-domain/ <br/>

備註 : 

0. ptstaiwan.github.io這個Repo的目的是用來更新Github Pages的預設domain , 改為newmedia.pts.org.tw

1. 限制空間1G / 流量100G / 1hr更新10次
   
   https://help.github.com/en/articles/what-is-github-pages?fbclid=IwAR2SVw6vLi3rF5yHcy0zODjlzV5zQ8fH2bSigNhyGC4XGWyOGaGZcHmLGRY#usage-limits

2. DNS設定問題 : 目前儲存在ptstaiwan下的 , 預設domain都是newmedia.pts.org.tw , 是從MIS申請 , 再申請一個就要重新設定DNS
   
   https://help.github.com/en/articles/setting-up-a-custom-subdomain

3. Github的解決方案只適合節目介紹頁或簡介頁 , 萬一流量較大 , 就要採用AWS(含CDN) , 同時舊的頁面也要導至AWS

