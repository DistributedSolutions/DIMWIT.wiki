
# Group Provider

## /api

### get-channel [POST]


+ Request (application/json)



    + Body

            {
                "jsonrpc": "2.0",
                "id": 0,
                "method": "get-channel",
                "params": "dc8420d1243395dd9b9d76ceb96059badf41d51b5953ca9cbfb7084075153b33"
            }        

+ Response 200 (application/json)



    + Body

            {
                "result": {
                    "rootchain": "dc8420d1243395dd9b9d76ceb96059badf41d51b5953ca9cbfb7084075153b33",
                    "managechain": "dc01ca817daf15d77050f61b3337078d26d958ce0c236aee2abd7c819ae46121",
                    "contentchain": "dc910277e5771761cb10bfe3b1fa447cbd22e33cfddbb8fa0973d0db55efa44e",
                    "pubkey1": "a3f4f584e8c0331cba57f099803e13ee9b17b76fdb7cb0caf0c13f6ef93682e0",
                    "pubkey2": "f7e3fd876728b376065985d5ea374c783fd9781bda7760d9d9f378bed05d3569",
                    "pubkey3": "b089f46e5c98987d5277a210692866f6a92867d7de38e6eaa08ca9d428c960ec",
                    "contentkey": "3fddbb249004d3424e4d4f78435b18faa6e0db6a6057a6f3b89ad242fdecc509",
                    "title": "RGojzogDPgSjZUxIGvoFucyxlMqUrQOuLgSFkKVfAMMzMsFgArLkjEvXDYYuIzIVMUGmmNQjQqTokDTlRNRdVsKNazWrQuqlyReb",
                    "site": "pQOYOaBrgbLCJbPvUOcO",
                    "longdesc": "aLmzSxhGumqzEqxPsuXtimbwGCdhnKCbkPouigPxpuagfJqYtMzEexUzfjSXTxWGGdUfYTnfFSWIkwTryYnkuzXeYjcQSnjXvuuz",
                    "shortdesc": "QGNrszktoFIqwRrGhbrJ",
                    "playlist": {
                        "Playlists": []
                    },
                    "thumbnail": {
                        "imgtype": 0,
                        "length": 3,
                        "image": "000102"
                    },
                    "banner": {
                        "imgtype": 0,
                        "length": 3,
                        "image": "000102"
                    },
                    "tags": {
                        "max": 4,
                        "tags": [
                            "Action",
                            "Drama"
                        ]
                    },
                    "suggestedchannels": {
                        "hashlist": []
                    },
                    "contentlist": [],
                    "creationtime": "2017-03-04T11:26:10-06:00"
                },
                "id": 0
            }        


