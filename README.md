<img src=".github/banner.jpg" alt="Swipe Animation: a fan of cards caught mid swipe, the last one orange and leaving the frame" width="100%">

# Swipe Animation

A Flutter study of four movements, dressed as an app for buying cinema tickets:

| You | What moves | How long |
|---|---|---|
| Swipe a card | The full-screen poster behind it slides to the same film | 250 ms |
| Tap a card | It grows into a detail page with actors and description | 500 ms |
| Tap "Buy Ticket" | The button shrinks, then the seat page slides up from the bottom | 200 ms, then 500 ms |
| Tap "Pay" | A success animation plays, then you are back home | 3 s |

<img src="screenshot/swipe.jpg" alt="Seat picker, movie card, payment success and movie detail screens" width="100%">

`flutter pub get`, `flutter run`, no keys needed. The motion comes from `carousel_slider`, `lottie` and Flutter's own animated widgets. The player on the seat page is `youtube_player_iframe`.

## Demo data

- Three films, from `lib/assets/json/cinema.json`
- 30 seats: 17 are marked reserved, the other 13 can be tapped
- The payment is simulated, and the total is fixed at Rp 300000, the price of all 30 seats
