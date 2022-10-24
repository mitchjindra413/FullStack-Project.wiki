```  
{
    entities: {
        listings: {
            1: {
                id: 1,
                owner_id: 1,
                street_address: '180 Geary St Fl 6',
                city: 'San Francisco',
                zip_code: '94108',
                state: 'California',
                country: 'USA',
                unique_type: 'OMG',
                property_type: 'apartment',
                max_guests: 12,
                night_price: 350,
                cleaning_fee: 50,
                description: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
                num_bedrooms: 5,
                num_beds: 2,
                num_baths: 3
            }      
        },
    
        reviews: {
            10: {
                id: 10,
                user_id: 1,
                listing_id: 1,
                description: 'A lovely stay!',
                cleanliness: 5,
                accuracy: 5,
                location: 5,
                value: 5,
                communication: 5,
                check_in: 5
            }
        },
    
        reservations: {
            50: {
                id: 50,
                user_id: 1,
                listing_id: 10,
                num_guests: 3,
                start_date: '2022-12-12',
                end_date: '2022-12-19'
            }
        },
    
        currUser: {
            2: {
                id: 2,
                first_name: 'Bill',
                last_name: 'Nye',
                email: 'billnye@mail.com',
                bio: 'Bill! Bill! Bill! Bill!'
            }
        }
    }

    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        reservation: ["Invalid dates"],
        review: ["All parts must be filled"]
    },

    session: { currentUserId: 2 }

}
``` 