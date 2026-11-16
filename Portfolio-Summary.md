# Android App: Movie Booking

Developed a dynamic Android cinema ticket booking application in Kotlin featuring remote JSON data retrieval, interactive seat selection controls, and stateful multi-activity navigation.

- Connected the application to external data sources asynchronously, using `runOnUiThread` handlers to safely fetch and instantiate movie models from network streams.
- Engineered seat selection and inventory tracking features with strict UI validation rules, updating remaining seats and seating selections dynamically.
- Passed custom data objects across activities using the `Parcelable` interface and handled intent result callbacks to keep main adapter views synchronized upon return.