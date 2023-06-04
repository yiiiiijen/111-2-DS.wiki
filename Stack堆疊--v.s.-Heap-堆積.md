# Stack堆疊
* 讓資料後進先出/先進後出的資料組織方式。
* 運作程序：
有個 function 先運作， function 的參數變數與傳回值指標都存放在 Stack 頂端，然後這個 function 呼叫另一個 function ，接著新呼叫的 function 將它的參數變數與傳回值指標包裹為一個包（稱為 frame ），然後將這個包壓在 Stack 的頂端。後來，當那個新呼叫的 function 執行完畢，系統會將 Stack 頂端，對應給那個 function 的 frame 退出，同時，程式回到前一個 function，這個 function 由 Stack 頂端的 frame 取回它的資料。

# Heap 堆積
* 保留一大塊夠用的記憶題，讓程式方便配置它所需要的資料。
* 一個堆放的空間。
* 程式可以有許多變數，而程式中所包含的各種變數所包含的資料，可以擺放在 Heap 的任何位置，並且，每一筆資料的大小都可以變大或變小。
* 在 Heap 中的每一筆資料，做為一個物件，可以附掛許多筆參考鏈路 (reference) ，而假如有一筆資料已經不受任何參考時，它之後會受 Garbage Collector 清除，而釋出所占用的空間。 
* 管理方式:各種系統有些微不同
e.g.某個系統，以配置陣列為例，要擴大一個陣列的配置空間時，它把舊的配置空間取消而留待 Garbage Collector 清除，然後，在 Heap 另外找一塊連續、完整的區域，來配置新的陣列儲存空間，於是這個陣列獲得新的儲存位置，以及新的資料大小。

資料來源:
[Stack 與 Heap 有何差別](https://medium.com/@yauhsienhuang/stack-%E8%88%87-heap-%E6%9C%89%E4%BD%95%E5%B7%AE%E5%88%A5-acdcc11263a0)