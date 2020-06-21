・save!,update!,create!の違いを記載  
save!・・・保存できない場合、例外を発生させる  
update!・・・既存レコードの更新、失敗した場合は例外を発生  
create!・・・オブジェクトの生成(new)と保存(save)をまとめて実行、失敗した場合例外を発生  
  
・find,find_by,whereの違いを記載  
find・・・idで検索する時に使用する、見つからない場合はRecordNotFoundが返る  
find_by・・・id以外で検索する時に使用(idも可)、複数条件指定可能、最初にヒットした１件が返ってくる。見つからない場合はnil  
where・・・複数条件指定可能、該当するデータが全て返ってくる、ActiveRecord::Relationクラスで返ってくる(配列みたいな感じ)  
