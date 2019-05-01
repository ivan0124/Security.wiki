假設金鑰交換雙方為Alice、Bob，其有共用曲線參數（橢圓曲線E、階N、基點G）。 
1) Alice生成隨機整數a，計算A=a*G。 #生成Alice公開金鑰 (`a`: ECC Private Key, `A`: ECC Public Key)
2) Bob生成隨機整數b，計算B=b*G。 #生產Bob公開金鑰 (`b`: ECC Private Key, `B`: ECC Public Key)
3) Alice將A傳遞給Bob。A的傳遞可以公開，即攻擊者可以獲取A。
    由於橢圓曲線的離散對數問題是難題，所以攻擊者不可以通過A、G計算出a。
4) Bob將B傳遞給Alice。同理，B的傳遞可以公開。
5) Bob收到Alice傳遞的A，計算S =b*A  #Bob通過自己的私密金鑰和Alice的公開金鑰得到對稱金鑰S
6) Alice收到Bob傳遞的B，計算S`=a*B  #Alice通過自己的私密金鑰和Bob的公開金鑰得到對稱金鑰S'
Alice、Bob雙方即得S=b*A=b*(a*G)=(b*a)*G=(a*b)*G=a*(b*G)=a*B=S' (交換律和結合律)，即雙方得到一致的金鑰S

* (ECC 密鑰產生原理請參考: [[ECC Key Theory Introduction]])
* [How to implement ECDSA](https://github.com/ivan0124/Security/tree/master/ECDSA_Sample)
