
# Group Provider

## /api -- (get-channel)

### get-channel [POST]


+ Request (application/json)



    + Body

            {
                "jsonrpc": "2.0",
                "id": 0,
                "method": "get-channel",
                "params": "dce0ac420ed47ee8de10c959e83bf4b9dd3462e461794df5338b5cd7775b57f3"
            }        

+ Response 200 (application/json)



    + Body

            {
                "result": {
                    "rootchain": "dce0ac420ed47ee8de10c959e83bf4b9dd3462e461794df5338b5cd7775b57f3",
                    "managechain": "dca086d1de69aebeb971b30899bf0764ba4628cc6f6875da37b7dcb82d38525f",
                    "contentchain": "dccd06e31cc235c27a91563d789dac93af38c7ed11e5ebf2a409ff7eb2bfed69",
                    "pubkey1": "2f4dc5771bf7d464bc6e6397946810a7a8ed66d31d0bbe9d9314bf91a644313b",
                    "pubkey2": "c7e0d688744d36ca7934a0ff284d3e220f350aa0f66ba53b2dd4d134437f6ddb",
                    "pubkey3": "9187a0e35a2e83012ceb29d857dcb57c6567801822a7ff1825d2cc7e7030fc78",
                    "contentkey": "9c936bac3014086f49fda5828d4e7cc21aa46e3e5274830283c58bdf5d72c28f",
                    "title": "LMEhvwEfxwsTjFikXfmQhRQDLpHHiGZwZECkRYNRwxmjKyfqZqEnUasEbGoJLpHAsAxQEIaQbSKucnZtcHXxEWxcgEHmZxiBxzSS",
                    "site": "iDimhpSHMwSKWSIrmZcm",
                    "longdesc": "PVoAgcTvGjsEMsqhxmLfFulmeBwMmtegGnRbKEElNIknHzwEvuVIyaapIKvwJUcDYrwacuLMmqSIpgAFrwRAFvUEMdveKcOanNuu",
                    "shortdesc": "LRfaePXBZkuZDJDCAvVv",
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
                            "action",
                            "classic"
                        ]
                    },
                    "suggestedchannels": {
                        "hashlist": []
                    },
                    "contentlist": [],
                    "creationtime": "2017-03-04T12:24:07-06:00"
                },
                "id": 0
            }        



## /api -- (get-content)

### get-content [POST]


+ Request (application/json)



    + Body

            {
                "jsonrpc": "2.0",
                "id": 0,
                "method": "get-content",
                "params": "dc6f8d7be8c6eaa027beddbf46ce5be79d7d13928a93a985bcda521f8812d117"
            }        

+ Response 200 (application/json)



    + Body

            {
                "result": {
                    "type": 0,
                    "contentchain": "dc6f8d7be8c6eaa027beddbf46ce5be79d7d13928a93a985bcda521f8812d117",
                    "rootchain": "dc20ecc0bd1835626bde74d798938c8254b309b634a54993603cafad5df9f583",
                    "title": "yZQmPAJbGsXnMOpZWuxmlHdZHltUvjmlRibPIRxhXhakrAdqtJBpQfJndTmqJNkXBybmSAYYFkiJvXPSVbQvlCNIFwwAhQUnwOKF",
                    "infohash": "f84f678dfe5d5390c897d0dd6786bb4bc4f06252",
                    "longdesc": "uDSegAwCraRpzzQfnqXmZRsuRhNHDRHzkHTGnLUWJuiHzFZMfJJOopGBdoMoHIaJdsjGytExFsvTuBjeovRgMyTfwMSIEqvNJprp",
                    "shortdesc": "wzZfnLIQRZVlGkoGAKHC",
                    "actionfiles": {
                        "FileList": [
                            {
                                "FileName": "lRSJHIpExqlCFUnyaGdGLawljSCbtIxnJkzHzFPXCNXjfpkMsH",
                                "Size": 4356350404189805315,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "TwYChYYJMJsNmPUAhJJNtovEKuYpGmfNApOcIyTOnqZrxmPCHx",
                                "Size": 533372525666283492,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "uddBglUnhuQmosZwffUpvBdyUdeywtQkDnRvqHMgiaPqyEzSvk",
                                "Size": 5324928184143465937,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "IeLkQaLKjtEAdLkmESiQUHUKQCeYFscUojqtGMGhTBMWDfCYYM",
                                "Size": 2811751805818133228,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "ophAseCMTgGVbqexdHBvEoyXXmgCqLOWDZEYspqKOkEXvEhRIs",
                                "Size": 5294041194721463854,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "jKQEcoJfctDlhgOLMdLWtKWqPiJdUuRPxWEyIotQnJrOeRerua",
                                "Size": 59818384869643197,
                                "Checksum": "00000000000000000000000000000000"
                            }
                        ]
                    },
                    "thumbnail": {
                        "imgtype": 0,
                        "length": 1,
                        "image": "ff"
                    },
                    "series": 0,
                    "part": [
                        0,
                        0
                    ],
                    "tags": {
                        "max": 4,
                        "tags": [
                            "drama"
                        ]
                    },
                    "creationtime": "2017-03-04T12:24:07.375977161-06:00",
                    "trackerlist": {
                        "trackers": [
                            "XVFizwqJgBcHXenzcTaUOeazbsGeapmIPVOWGlLXiPyZlgIaYyQhwosgPaJXYCnaEihAhqrfEgtcXydKoYGPEhmjmaMtpdRgjCLg",
                            "okauiAoyexwcgJyULohAFaFnPRKnCudlDGojbCJoJgfDBaRjACfoLNWXvWUehabhdvQDxNZxSBxGpJKcLSlHDXrDVQhJvKDBtNgh",
                            "feiceMXhYTDgbEVKPDorKtPnFQsqLKPOtRUfWVadMEThdoHmVUDkpoIMlrpcZiUfxjWvmXxmyhSxnvcHFnwlGFnSAnqBOhJqCHbH"
                        ]
                    },
                    "filelist": {
                        "FileList": [
                            {
                                "FileName": "KRkestRsMPQclKhdoOJxwgQfaAPEDcFQnJfKsDctaGdUwEWmZn",
                                "Size": 702310931645113712,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "zSCcTAYYUKGihCFwYLPQuVpJYWaBwMfIqnjTHyFZDqUKqhLyhp",
                                "Size": 8196555720686959965,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "KiSiTKvIUwPrdugWYFURKCHTNylqqHMbfckeCwfqawLiwbsYOC",
                                "Size": 2470764250594470373,
                                "Checksum": "00000000000000000000000000000000"
                            },
                            {
                                "FileName": "GWKLaSWmBltLbdFrRnsdifdRbirVAPPyGxzPYSfqQHnRgjLIpr",
                                "Size": 4357296486150457920,
                                "Checksum": "00000000000000000000000000000000"
                            }
                        ]
                    }
                },
                "id": 0
            }        

## /api -- (get-stats)

### get-stats [POST]


+ Request (application/json)



    + Body

            {
                "jsonrpc": "2.0",
                "id": 0,
                "method": "get-stats",
                "params": ""
            }        

+ Response 200 (application/json)



    + Body

            {
                "result": {
                    "totalchannels": 5,
                    "totalcontent": 2
                },
                "id": 0
            }        

