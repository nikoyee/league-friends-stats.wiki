# Users
* id: Number
* name: String
* friend_list_id: Number
* created_at: Date
* updated_at: Date

# Friends List
* id: Number
* users_id: Number
* friends_id: String (JSON)
* created_at: Date
* updated_at: Date

# Friends
* id: Number
* data: String (JSON)
* summoner_id: Number
* created_at: Date
* updated_at: Date

User has one friends_list   
Friends List has many Friends