## Overview

Overview of the Recipe App is shown below. The app will be ran with React Native framework. It gives us possibility to easily develop to both Android and iOS. In React, Redux will be used to manage states. It takes care of all events and business logic with it's reduces. Reducers can be dispatched from "smart" components. Those component also get the data from Redux store, and are responsible to pass it to it's child components.

All data will be hardcoded at start. Later in development Firebase will be included. Currently hardcoded data makes development easier and let's us focus in the design instead of the connection. Data is still fetched with reducer, so implementing Firebase later on will go smoothly.

[[images/Top_Layer.png]]

## Data model

Data in the app will be initially simple. Data will mostly consist of recipes. Other data will be mostly for storing preferences, bookmarks and recently viewed. Recipe data will be initially hardcoded, but later in development changed to update local storage from Firebase. Preferences, bookmarks and recently viewed will be stored also locally. The storing is handled by Redux Persist library, which saves Redux store to device.

Image below represents App main data format. Store contains mostly user specific information. This allows for example storing preferences. Redux Persist also allows not to save all of the store, if is needed to add values that doesn't need storing between sessions. Main data of the app is "Recipes". Initially recipes are presented with markdown formatting, excluding title and tags. Tags are used for filtering and title also for string search.

[[images/Data_Layer.png]]