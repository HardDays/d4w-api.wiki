# Bookings notifications

## Channel Name

BookingsChannel

## Subscription parameters

* token

## Description

Events sent to coworking receptionists and creators.

Each event described by two fields - _event_type_ string and _boooking_ object

## Events

1. Booking created - _event_type_: "created"
2. 15 minutes before booking start - _event_type_: "before_start"
3. 10 minutes after booking start - _event_type_: "after_start"
4. 5 minutes before booking finish - _event_type_: "before_finish"
5. User cancel booking - _event_type_: "cancel"
6. User add more time to booking - _event_type_: "extending"
7. User want to leave coworking - _event_type_: "leaving"

## Example in Angular:

```export class AppComponent {
  title = 'app';
  constructor(private ng2cable: Ng2Cable,
              private broadcaster: Broadcaster) {
      this.ng2cable.subscribe('wss://d4w-api.herokuapp.com/cable?token=13f5781b93c2bf788265c76bd6e53932c9f09fc5fb1cfdf185454a54cd0dbda1', 'BookingsChannel');
      this.broadcaster.on<JSON>('BookingsChannel').subscribe(
        message => {
          console.log(message['event_type']);
          console.log(message['booking']);
          if (message['event_type'] == 'created'){
              //do something
          }else if (message['event_type'] == 'before_start'){
              //do something
          }
          
        }
      );
  }
}
```