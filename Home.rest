**Team Features**
 1. Suggestion
 2. Checkpoint
 3. Comment

_**Suggestion**_
**GET /suggest/{studentId}/{videoId}**
	Res: videoList: [{
		videoId: int
		videoName: String
		Lecturer: String
		videoThumnail: String
        }]
**GET /comment/{videoId}**
	Res: commentId: [{
		commentId: int
		Content: String
		postUserInt: long
}]
POST /comment
	Req: {
		Content: String
		postUserId: long
		videoId: int
}
DELETE /comment
	Req: {
		commentId:int
		postUserId:int
}
	Res {
		commentId:int
		deleteStatus:boolean
}
Grouplearning
Create a group
POST /grouplearning/party
	Req:{
		studentId: long //หัวหน้าห้อง
}
Res: {
	roomId: int
	roomPin: int //รหัส
	roomLeader: long
}
Join to a group
POST /grouplearning/party/join
	Req: {
		roomPin: String
		studentId: long
		Name: String
}
Res: {
	roomId: int
	roomLeader: long
	Members: [{
	studentId: long
	Name: String
}]
redirectUrl: String
}
