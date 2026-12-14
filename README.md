# 友達管理 Web アプリ（Flask）

ログインしたユーザーが、知り合った人の連絡先やメモを記録・管理できる Web アプリです。

## できること
- ユーザー登録・ログイン・ログアウト（パスワードはハッシュ化して保存）
- ダッシュボードで自分の友達一覧を表示
- 友達の追加・編集・削除（名前、連絡先、出会った日、メモ）
- ユーザーごとにデータを分離（自分の登録分だけ表示）

## 使った技術
- Python / Flask
- Flask-Login（認証）
- Flask-SQLAlchemy ＋ SQLite（データベース）、Alembic マイグレーション
- Jinja2 テンプレート、CSS

## 動かし方
```bash
pip install flask flask_sqlalchemy flask_login flask_migrate
python app.py
```
ブラウザで http://127.0.0.1:5000 を開きます。
