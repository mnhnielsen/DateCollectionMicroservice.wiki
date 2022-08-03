# API endpoints
A list of Team 5 Data Collections services made available to the other teams. The services include:

- A Data providing service
- A Data visualization service

Both services can be accessed either through the team domain: [http://opensuse.stream.stud-srv.sdu.dk/{serviceName}](http://opensuse.stream.stud-srv.sdu.dk/%7BserviceName%7D), or the production domain: [http://stream.stud-srv.sdu.dk/{serviceName}](http://stream.stud-srv.sdu.dk/%7BserviceName%7D)

- Data providing service = service01
- Data visualization service = service02

## Data providing service

This is the service that will provide data collected from the platform. Overall the data provided will be regarding a:

- User
- Song
- Artist
- Advertisement
- The system overall or individual microservices

#### GET
| Protocol | Endpoint | Response data | Description |
|----------|----------|---------------|-------------|
| GET | /users/{id} | {"Name": "Steven Mullins", "E-mail": "[ruizjeffrey@gmail.com](mailto:ruizjeffrey@gmail.com)", "Gender": "female", "Country": "Bangladesh", "Age": "49"} | Get name, email, gender, country and age of a specific user with their id |
| GET | /admins/{id} | True/False | Get confirmation whether a certain ID is a admin's ID |
| GET | /users/{id}/songs | \[{"song": {"_id": "c9327c84-b5c6-492f-a17a-421e0dae88c9", "title": "Senior artist", "genre": "World", "artist": "Logan Williams Jr."}, "timestamp": "2021-10-25T19:57:40"}, (...)\] | Get a specific user's listening history with timestamps |
| GET | /users/{id}/searches | \[{"searchterm": "His person work", "timestamp": "2021-10-25T16:02:34"}, (...)\] | Get a specific user's search history with timestamps and searchterm |
| GET | /users/{id}/songs/{id}/amount_played | {"plays": 3} | Get the number of times a specific user has played a specific song |
| GET | /users/{id}/artists/{id}/amount_played | {"plays": 5} | Get the number of times a specific user has played a specific artist |
| GET | /users/{id}/artists/top | \[{"artist": "Emma Boyer", "plays": 7}, {"artist": "Megan Lewis", "plays": 7, (...)\] | Get the top artists for a specific user |
| GET | /users/{id}/songs/top | \[{"song": "Less cut service", "plays": 7}, {"song": "Question sell later", "plays": 7}, (...)\] | Get the top songs for a specific user |
| GET | /users/{id}/genres/top | \[{"genre": "Dance )", "plays": 11}, {"genre": "Jazz", "plays": 11}, (...)\] | Get the top genres for a specific user |
| GET | /users/{id}/recommendation/artists | \[Drake, Kanye, (...)\] | Get a list of recommendations artists |
| GET | /users/{id}/recommendation/songs | \[hello, I see fire, (...)\] | Get a list of recommendations songs |
| GET | /songs/{id}/amount_played | {"plays": 828} | Get the number of times a specific song has been played |
| GET | /artists/{id}/amount_played | {"plays": 759} | Get the number of times a specific artist has been played |
| GET | /artists/top | {"artist": "Cassie Michael", "plays": 447}, {"artist": "Nicholas Haynes", "plays": 446}, (...) | Get the top 10 played artists from the last week |
| GET | /songs/top | {"artist": "Cassie Michael", "plays": 447}, {"artist": "Nicholas Haynes", "plays": 446}, (...) | Get the top 10 played songs from the last week |
| GET | /advertisements/{id}/amount_clicked | {"advertisement": "###", "clicked": 447} | Get amount of clicks of advertisement |
| GET | /logs/{namespace} | A webpage showing the logs of namespace with filters and search function | Get logs from a given namespace |

#### POST
| Protocol | Endpoint | Request body | Response data | Description |
|----------|----------|--------------|---------------|-------------|
| POST | /users | {} |  | Post ID, name, email, gender, country, age and creation timestamp of a specific user |
| POST | /admins | {} |  | Post ID and creation timestamp of a specific admin |

## Data Visualization service

This service will visualise the data collected into charts and maps, so it can be further analyzsed and patterns can be observed.

The visualisation will regard

- Total users
- Contries and region of users

There is only one endpoint for this service, since it's a collected visualization.
| Protocol | Endpoint | Response data | Description |
|----------|----------|---------------|-------------|
| GET | /visuals | A website of a collected visualization | Get |

# Full code snippets

## Snippet 2
```python
@app.route('/ads/<id>/amount_clicked')
def ad_amount_clicked(id):
    results = elastic.search(index="adclicks.team05.t05-fakemicroservice", doc_type="_doc", body={"query": {
        "bool": {
            "must": [
                {"match": {"ad": id}}]}}})
    x = results['hits'].get("total").get("value")
    clicks = {
        "clicks": x
    }

    return jsonify(clicks)
```
## Snippet 3
```python
@app.route('/users/<id>/recommendation/songs')
def get_multiple_song_matches(id):

    multiple_users_top_songs = get_multiple_users_top_songs(id)
    if(multiple_users_top_songs == None):
        return "The user has not listened to songs"
    elif(len(multiple_users_top_songs)== 0):
        return get_user_recommendations_songs(id)

    sortedList = sorted(multiple_users_top_songs, key=lambda x: x['freq'], reverse=True)

    return jsonify({"collaborative" : sortedList})
```
## Snippet 4
```python
def get_user_recommendations_songs(id): 
    timeintervarl = "30"
    topGenreResult = elastic.search(index="songstarted.team05.t05-fakemicroservice", doc_type="_doc", body={"query": {
        "bool": {
            "filter":
                {"range": {"timestamp": {"gte": "now-" +
                                         timeintervarl + "d/d", "lt": "now/d"}}},
            "must": [
                {"match": {
                    "user": id
                }}
                ]
        }
    },
        "aggs": {
        "genres": {
            "terms": {
                "field": "song.genre.keyword"
            }
        },
        "songs": {
            "terms": {
                "field": "song.title.keyword"
            }
        }
    }})
```
## Snippet 5
```python
    topGenreResult = elastic.search(index="songs", doc_type="_doc", body={
        "query": {
            "bool": {
                "should": topgenres,
                "must_not": topSongs
            }
        }
    })
```
## Snippet 6
```python
def get_multiple_users_top_songs(user):
    matching_users = find_matching_users(user)
    songs = []

    if(matching_users == None):
        return None
    elif(len(matching_users)==0):
        return []

    for i in matching_users:
        songs.extend(get_top_songs(i))
```
## Snippet 7
```python
    #changing a lists size while iterating might cause problems
    unique_songs = set(songs)
    songsWithfreq = []
    for i in unique_songs:
        count = songs.count(i)
        freq = count/len(songs)

        
        songsWithfreq.append({
            "song": i,
            "freq": freq}) 
    
    
    return songsWithfreq
```
## Snippet 8
```python
def find_matching_users(user):

    favourite_song = find_favorite_song(user)
    if(favourite_song == None):
        return None

    userQueryResult = elastic.search(index="songstarted.team05.t05-fakemicroservice", doc_type="_doc", body={"query": {
        "bool": {
            "must": [
                {"match": {
                    "song.title.keyword": favourite_song
                }}
            ]
        }
    },
        "aggs": {"user": {"terms": {"field": "user.keyword", "exclude": user}}}})

    topUsers = []
    
    for i in userQueryResult['aggregations']['user']['buckets']:
        topUsers.append(i["key"])

    return topUsers
```
## Snippet 9
```python
def get_top_songs(id):
  

    songQueryResult = elastic.search(index="songstarted.team05.t05-fakemicroservice", doc_type="_doc", body={"query": {
        "bool": {
            "must": [
                {"match": {
                    "user": id}}]}},
        "aggs": {"songs": {"terms": {"field": "song.title.keyword", "exclude": find_favorite_song(id)}}}})

    topSongs = []
    
    for i in songQueryResult['aggregations']['songs']['buckets']:
        topSongs.append(i["key"])
    return topSongs
```

## Snippet 12
```python
testing = urllib.request.urlopen(domain + '/service01/users')
    users = testing.read().decode('utf-8')

    found = False
    while(not found):
        idstart = users.find("\"")+1
        idend = idstart + 36
        userid = users[idstart:idend]

        testing = urllib.request.urlopen(domain + '/service01/users/'+userid+'/searches')
        output = testing.read().decode('utf-8')
        if(len(output) > 8):
            found=True
        else:
            users = users[idend+2:len(users)]
```

```python
@app.route('/songs/top')
def get_top_songs():
    # Get top 10 songs started the last week
    results = elastic.search(index="songstarted.team05.t05-fakemicroservice", doc_type="_doc", body={"query": {
        "bool": {
            "filter":
                {"range": {"timestamp": {"gte": "now-7d/d", "lt": "now/d"}}}}},
        "aggs": {"songs": {"terms": {"field": "song.title.keyword", "size": 10}}}})

    topsongs = []
    for i in results['aggregations']['songs']['buckets']:
        data = {
            "song": i["key"],
            "plays": i["doc_count"]
        }
        topsongs.append(data)

    return jsonify(topsongs)
```
# Sources

[1][Recommender system - Wikipedia](https://en.wikipedia.org/wiki/Recommender_system)

[2][Netflix Subscriber and Growth Statistics: How Many People Watch Netflix in 2021? (backlinko.com)](https://backlinko.com/netflix-users#time-spent-with-netflix)

[3][Stream of context: Your guide to everyday audio moments | Spotify Advertising](https://ads.spotify.com/en-US/stream-context-guide-everyday-audio-moments/)

[4][Privacy policy - Spotify](https://www.spotify.com/ro-en/legal/privacy-policy/#3-personal-data-we-collect-about-you)

[5][How Spotify Recommends Your New Favorite Artist | by Clark Boyd | Towards Data Science](https://towardsdatascience.com/how-spotify-recommends-your-new-favorite-artist-8c1850512af0)

[5.1][Diagram of discover weekly recommendation flow](https://miro.medium.com/max/700/0*Vfv_8ry8MCvPn2lX.png)

[6][How Netflix’s Recommendations System Works](https://help.netflix.com/en/node/100639)

//Note: if a user listens to the song for less than 30 seconds

[7][Contextualize Your Listening: The Playlist as Recommendation Engine](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.302.1754&rep=rep1&type=pdf) (Page 36+)

[8][How Broken Metadata Affects the Music Industry (And What We Can Do About It)?](https://soundcharts.com/blog/music-metadata) - Metadata types

[9][Organize your music](http://organizeyourmusic.playlistmachinery.com/) - Recommendation metadata

[10][Spotify’s Event Delivery – The Road to the Cloud (Part III)](https://engineering.atspotify.com/2016/03/10/spotifys-event-delivery-the-road-to-the-cloud-part-iii/)

[11][Spotify Revenue and Usage Statistics (2021)](https://www.businessofapps.com/data/spotify-statistics/)

[12][SoundCloud Case Study](https://aws.amazon.com/solutions/case-studies/soundcloud/)

[13][Spotify’s Event Delivery – Life in the Cloud](https://engineering.atspotify.com/2019/11/12/spotifys-event-delivery-life-in-the-cloud/)

[14][How To Measure Active Users (And Everything You Need To Know).](https://www.opentracker.net/article/active-users-how-to-measure-it/)

[15][Stats for Spotify: View your personal spotify statistics](https://www.statsforspotify.com/)

[16][Spotify Unwrapped: How we brought you a decade of data](https://engineering.atspotify.com/2020/02/18/spotify-unwrapped-how-we-brought-you-a-decade-of-data/)

[17][The Importance of Scalability In Software Design](https://www.conceptatech.com/blog/importance-of-scalability-in-software-design)

[18]Confluent Kafka Definitive-Guide Complete  (Page 16)

[19][Microservice Architecture Best Practices: Messaging Queues](https://dzone.com/articles/microservice-architecture-best-practices-messaging)

[20][What is considered personal data under the EU GDPR? - GDPR.eu](https://gdpr.eu/eu-gdpr-personal-data/)

[21][GDPR compliance checklist - GDPR.eu](https://gdpr.eu/checklist/)

[22][What is a log file](https://www.humio.com/glossary/log-file/)

[23][https://help.netflix.com/legal/privacy](https://help.netflix.com/legal/privacy) direct and behaviour data

[24][[https://flixpatrol.com/top10/netflix/](https://flixpatrol.com/top10/netflix/) Top netflix content in the world

[25][https://www.businessofapps.com/data/netflix-statistics/](https://www.businessofapps.com/data/netflix-statistics/)