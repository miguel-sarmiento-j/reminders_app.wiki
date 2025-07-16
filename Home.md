# Reminders APP
You will be able to create digital agendas for public places. Although nothing prevents you to use it personally,it was mainly built as a shared resource to schedule not specific time events, but events that happen during a day.
## System description
As mentioned before, the type of events to be recorded at this system are all happening during the hole day, it means, you cannot schedule an specific time for any event to happen, only a date. Having said that, we can identify two event types:
* **Information:** Information events will 'happen' during one day, which means they automatically appear by the beginning of the day, and disappear by the end of the day: There is no user interaction with this type of event.
* **Task:** Task events generally involves an action that must be performed, because of that, this event type will 'happen' until the user confirms the action was performed. Task events will be visible since the beginning of the scheduled day, and until the end of the day the user confirms the task was done.

### Event Recurrence
Both Information and Task events can be scheduled to happen recurrently, as below.
* Periodically Daily: Event will happen every x days, counting from the 'start date'.
* Periodically Weekly: Event will happen every x weeks, counting from the 'start date'.
* Periodically Monthly: Event will happen every x months, counting from the 'start date'.
* Periodically Yearly: Event will happen every x years, counting from the 'start date'.

**Task Variant**: Task's period can be calculated based on the 'start date', or it can be calculated according with the acknoledge date: if required, next occurrence of an specific task can be calculated has the date when the user acknowledged the task completion plus _x_ amount of days.

## System components
<img width="1444" height="684" alt="image" src="https://github.com/user-attachments/assets/31bd0cad-7259-4ebe-9b50-0be2ddb322a1" />


