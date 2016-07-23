GET /worlds    List all worlds in cluster

GET /worlds/<id>/  Get details on particular world
PUT /worlds/<?id> Create new world

    {
        "name": "Earth20",
    }


PUT /worlds/<id>/<type>     Add new singelton actor to the world

    {
        "spawn": {
            "name": "Cool Place",
            "type": "singelton",
            "loc": {
                "lat": 36.645342,
                "long": 45.23245
            }
        }
    }

PUT /worlds/<id>/<type>     Add new randomly spawning item to the world

    {
        "spawn": {
            "type": "random",
            "spawn-odds": .1   // The chance that any check will spawn an item of this type
        }
    }

PUT /worlds/<id>/<type>     Add new spawner

    {
        "spawn": {
            "type": "spawner",
            "loc": { // The location of a spawn point, and how far spawned items will spawn or travel
                "lat": 36.645342,
                "long": 45.23245
            },
            "cadence": "10m",
            "range": "100miles",
            "unspawn": "30m"
        }
    }
