Eraser.io database config file.

Preview url: https://app.eraser.io/workspace/lNL37P4M3i1YDUz8kvkB?origin=share&elements=qlVCWk-BR4ygl0XwU0NIMw
```
users [icon: user] {
  id string pk
  name string
  email string
  google_id string
  password string
  remember_token string
  created_at ?timestamp
  updated_at ?timestamp
}

chats [icon: chat] {
  id string pk
  message string
  user_id number
  mentioned_user_id ?number
}

conversations [icon: inbox] {
  id string pk
  uuid string
  sender_id number
  receiver_id number
  message string
  read_at ?timestamp
  created_at ?timestamp
  updated_at ?timestamp
}

chats.user_id > users.id
chats.mentioned_user_id > users.id
conversations.sender_id <> users.id
conversations.receiver_id <> users.id
```