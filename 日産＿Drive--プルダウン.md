６・共通コンポーネント
- Select Function 
  - CARS:User RoleテーブルのCARS Role Codeに値が設定されていること
  - SANGEN:User RoleテーブルのSANGEN Role Codeに値が設定されていること

- KAWASAKI KAORU
  - Language 
  - Date Format 
  - Timezone
ユーザ毎に保持する言語、日付形式、タイムゾーンを変更可能にする。

CARS機能にメニューを追加し、Admin機能に遷移できる
- Views  
- Create
- Search
- Admin

7.共通画面
- Region
- Company
- Department
- User

8.ユーザ管理機能
「ユーザ新規登録申請画面」
- General
  - User ID
  - User Name
  - Email
  - Country
  - Date Format
  - Timezone
  - Language
  - Date Format

- User Role
  - Region
  - Company
  - Department
  - Country
  - User Type
  - Reference Range
  - First Contact
  - Approver
  - PCN Approver
  - Read Only
  - Restricted Access
  - TR Direct Publish
  - Breakdown Engineer
  - Responsibility
  - Territory
  - Function

- Workflow&History
  - Date
  - Old Status
  - By
  - Action Taken
  - New Resp
  - New Status

- Assign modal
  - Region 
  - Company
  - Department
  - User
.Department User Approverが存在すれば、選択可能
.Department User Approverが存在せず、Company Administratorが存在すれば、Company Administratorを選択可能
.Company Administratorが存在しなければ、Region Administractorが選択可能。
.選択肢が、1ユーザーしか存在しない場合、デフォルトで[Send To]に設定

9.マスターデータ管理機能
「keyword一覧画面」
- Workflow
- Views
- Create
- Search
- Admin
- Mode Code
- Alias
- Value(English)
- Value(Japanase)
- Region

「keyword新規登録画面」
- Workflow
- Views
- Create
- Search
- Admin
- Status

「keyword詳細画面」
- Workflow
- Views
- Create
- Search
- Admin
- General
- Work