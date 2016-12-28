|    항목         | 데이터 타입  |  설명     |
|:----------:| :----------:|:----------:|
| idx             | Integer      | 글 번호 - Auto increament |
| content     | String       | 글 내용   |
| created_at | Timestamp | 글 생성 시각 - GMT+9 |
| modified_at | Timestamp | 글 수정 시각 - GMT +9 |
| email | String | 작성자 이메일 |
| passwd | String |  SHA256 으로 암호화된 비밀번호 |