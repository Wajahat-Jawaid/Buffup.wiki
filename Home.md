Welcome to the Buffup wiki!
# Buffup SDK
Integrate the SDK into your Android app and enjoy the buffs!

# TEST REQUIREMENTS & THEIR RESPECTIVE SOLUTIONS
**_Expose a function to retrieve the list of available Streams to the host App_**

`BuffApi` is the API wrapper inside **Buffup** library module which exposes all API methods. Inside that, there is a method with `_fun fetchStreams(streamsListFetchedListener: OnStreamsListFetchedListener)_`. It receives the event listener callback i.e. `OnStreamsListFetchedListener`. On API response's error/success, it fires respective event to notify the activity from host app

**_Expose a view that the host App will add in the UI over the video stream to display the Buffs_**

`BuffView` is the Custom View which manages creation, configuration of the whole Buff Controller. Any 3rd party application can show the view simply by adding in their XML like

`
        <com.wajahat.buffup.views.BuffView
            android:id="@+id/buff_view"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_alignParentBottom="true"
            app:buff_should_alert_before_ending="true" />
`

**_Handle all the business and UI logic to display the Buffs over the video in the view_**