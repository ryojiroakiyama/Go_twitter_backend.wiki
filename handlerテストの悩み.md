# 問題点
- テスト以外でもコンパイルされるという無駄がある  
- DBをmapを使ってモックしてみたが, テストを作る上でコストが高すぎる気がする  
DBのように動く機能を用意せずに, 毎テスト期待する挙動をベタ書きしてみたが大変(でもこれが主流かも)  
-> 下のコード参照, 大変すぎるから何か書き方ミスってると思う  
今回は一つの関数内で複数回同じ機能を使用したりしているので, 呼び出されるごとに挙動を変えるような動きをつけたかった  
-> そういうメソッドを作ればいけるから挙動の定義でもできないことはない  

# 改善点
各テストパッケージではその中でテスト処理を完結させる(他テストパッケージをimportしない)  
テストパッケージが大きくなるようなコードを書かない(今回だとhandler/accountとかをusecase的な機能とさらに分けるべき?)  
handler系のパッケージはhandlerテストパッケージでテストすべき 
## その他改善点
テストが追加しやすくなったり可読性上がると思って, 各テストファイルの内容はなるべくそのファイル内で書くようにしたが,  
やっぱり被る機能はまとめた方が後の編集が楽.   
## 留意点
 _test.goのみで構成されたディレクトリ, パッケージは作れない(テスト対象パッケージがあってのテストパッケージ)  
 _testパッケージはimportのやり方が(今の所)分からない  

# 疑問
複数のテストパッケージで共有したい機能をテスト時のみコンパイルするような形で実現することは可能か？  
DBのモックの例を色々知りたい  



# timelines_testで挙動を書くことでdaoモックしようとしたやつ
```
package timelines_test

import (
	"context"
	"yatter-backend-go/app/domain/object"
	"yatter-backend-go/app/domain/repository"
)

const registeredUser = "john"

// 必要最低限の挙動を実装
type daoMock struct{}

func (d *daoMock) Account() repository.Account {
	return &accountMock{}
}
func (d *daoMock) Status() repository.Status {
	return &statusMock{}
}
func (d *daoMock) Relationship() repository.Relationship {
	return nil
}
func (d *daoMock) InitAll() error {
	return nil
}

type accountMock struct{}

func (r *accountMock) FindByUsername(ctx context.Context, username string) (*object.Account, error) {
	return &object.Account{
		Username: registeredUser,
	}, nil
}
func (r *accountMock) Create(ctx context.Context, account *object.Account) (object.AccountID, error) {
	return 0, nil
}
func (r *accountMock) Following(ctx context.Context, username string, limit int64) ([]object.Account, error) {
	return nil, nil
}
func (r *accountMock) Followers(ctx context.Context, username string, since_id int64, max_id int64, limit int64) ([]object.Account, error) {
	return nil, nil
}

type statusMock struct{}

func (r *statusMock) FindByID(ctx context.Context, id object.StatusID) (*object.Status, error) {
	return nil, nil
}
func (r *statusMock) Create(ctx context.Context, Status *object.Status) (object.AccountID, error) {
	return 0, nil
}
func (r *statusMock) Delete(ctx context.Context, status_id object.StatusID, account_id object.AccountID) error {
	return nil
}
func (r *statusMock) AllStatuses(ctx context.Context, since_id int64, max_id int64, limit int64) ([]object.Status, error) {
	return nil, nil
}
func (r *statusMock) FollowingStatuses(ctx context.Context, username string, since_id int64, max_id int64, limit int64) ([]object.Status, error) {
	return []object.Status{}, nil
}
```