 cd tmp>git clone 倉儲>cd 倉儲>git checkout gh-pages>git config user.email 40423243@gm.nfu.edu.tw>git config user.name 40423243>複製的檔案到TMP>git add -A>git commit -m "initial add">git push origin gh-pages

git config --global http.proxy http://proxy.mde.tw:3128

git config --global https.proxy http://proxy.mde.tw:3128

git config --global user.name "40423243"

git config --global user.email 40423243@gm.nfu.edu.tw

git branch gh-pages 建立分支
git checkout gh-pages 簽出分支版本資料
git submodule add -b gh-pages 網址 組別
拉回所有子模組的對應版本內容 git pull origin gh-pages --recurse-submodules 
拉回 master 分支 git pull origin master --recurse-submodules
將所有子模組的對應版本更新到目前最新提交 git submodule foreach "(git checkout gh-pages; git pull)&"
git submodule update --init --recursive 將此對應版本的子模組取到近端