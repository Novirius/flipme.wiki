```{
    entities: {
        users: {
            1: {
                id: 1,
                username: "doggo",
                email: "doggo123@email.com"
            }
        },
        folders: {
            1: {
                id: 1
                title: Vocabulary
                description: My vocab
            }
        },
        decks: {
            1: {
                id: 1
                title: English
                cardIds: [1,2,3]
            }
        }
        cards: {
            id: 1,
            front: "word",
            back: "define word"
            set_id: 1
        }
        categories: {
            id: 5
            name: "Science"
        }

     }
    ui: {
        modal: null
    }
    errors: {
        session: []
        folder: []
    }
    session: {
        id: 5
    }
}