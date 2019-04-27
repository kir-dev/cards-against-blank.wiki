	User
	  username: string
	  email: string
	  password: string

	WhiteCard
	  text: string
	  creator: User

	BlackCard
	  text: string
	  pick: integer
	  creator: User

	Deck
	  name: string
	  creator: User
	  white_cards: WhiteCard[]
	  black_cards: BlackCard[]

	Room
	  name: string
	  game_started: boolean
	  visibility: integer		// 0: public, 1: unlisted
	  owner: User
	  czar: Player
	  players: Player[]
	  white_deck: WhiteCard[]
	  black_deck: BlackCard[]

	Player
	  user: User
	  points: integer
	  hand: WhiteCard[]
