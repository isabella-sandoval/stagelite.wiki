```js

{
   entities: {
        users: {
            1: {
                id: 1,
                email: 'email@aa.com'
                first_name: 'James'
                last_name: 'Brown'
                city: 'Barnwell'
            }
        },
    
        events: { 
            1: {
                id: 1,
                date: '31 October, 2020'
                time: '9:00PM'
                title: 'Spooky Night'
                organize_id: 1
                venue: 'Circle Theatre'
                address: '325 Academy St, Barnwell, SC 29812'
                latitude: 
                longitude:
                capacity: 400
                price: 25
                age_restriction: true
                genre_id: 13
                ticket_link: 'http://www.jamesbrown.com/shows'
                quantity: 4
                at_capacity: false 
            }
        },
        
        genre: {
            1: {
                id: 1
                genre: 'soul'
            }
        },


        tickets: {
            2: {
                id: 2
                user_id: 1
                event_id: 3
                quantity: 2
            }
        },
    
        session: {
            currentUser: 1
        },

        ui: {
            modalOpen: true
        },

        errors: {
            userErrors: [],
                sessionErrors: [],
                    postErrors: []
        }

}