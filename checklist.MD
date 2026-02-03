<!-- TODO: UI -->

1. searchbar
    - UI done ✅
2. searchresult (display the TrackList)
    - UI done ✅
3. playList (display the TrackList)
    - UI done ✅
4. trackList (list of Tracks)
    - UI done ✅
    - imported into both SearchResult and Playlist
    - import Track into Tracklist
5. track
    - UI done ✅

<!-- TODO: Functionality -->

1. Managing Hooks (state hooks and effect hook)
    - State hook (helps us to manage data across the application lifecycle)
        - It can be managed globally; or
        - It can be managed locally (in its own component)
    
2. Prop-drilling
    - in the past, properties are returned as props
        - examples of accesing the properties: 
            - props.property_name1
            - props.property_name2
    - today, use the destructuring assignment to access a property
        - {property_name1, property_name2}
    - when accessing arrays, use the '?' to manage conditional rendering
    - In Tracklist.js, we discovered
        - implicit return (ES6)
        - apply a key property to each element in an map function to render components

3. Eventhandlers
    - addTrack(), found in SearchResult.js
    - removeTrack(), found Playlist.js

<!-- TODO: To follow up -->

3. Apply a Search handler

4. Fetch results from Search handler
    - custom script to manage the fetch request to Spotify API

    Your email needed to add you to the spotify api (the one you signed up to spotify)

5. Saving a playlist by a custom name