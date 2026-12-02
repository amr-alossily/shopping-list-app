# Shopping List App

A shopping list app built with **Kotlin and Jetpack Compose**. You can add, edit and delete items, and attach a delivery address that the app finds from your current location on a map.

This is a course project from *The Complete Android 14 & Kotlin Development Masterclass* (Denis Panjuta). I wrote it step by step while learning Compose.

## Features

- Add an item (name and quantity) from an `AlertDialog`
- Edit an item in place, or delete it
- Ask for location permission, get the current location, and show it on a Google Map with a marker
- Turn the coordinates into a readable address with the Google Geocoding API

## What I practiced

- Compose state with `remember` and `mutableStateOf`, and updating a list with `copy()`
- `LazyColumn` for the list
- Navigation between screens with `NavHost`
- MVVM: `LocationViewModel` keeps the location and the address
- Retrofit with a `suspend` function and Coroutines (`viewModelScope`)
- Runtime permissions with `rememberLauncherForActivityResult`

## My Changes to the Course Version

- The quantity is read with `toIntOrNull() ?: 1`, so an empty or wrong quantity no longer crashes the app.
- The quantity field is cleared after adding an item, and both fields have labels.

## Run it

Add your own Google Maps / Geocoding API key in place of `YOUR_API_KEY` in `AndroidManifest.xml` and `LocationViewModel.kt`.
