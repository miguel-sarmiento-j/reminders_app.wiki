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
Let's identify three entities at system level:

<img width="340" height="150" alt="image" src="https://github.com/user-attachments/assets/31bd0cad-7259-4ebe-9b50-0be2ddb322a1" />

* Scheduler:
> * Entity Type: User
> * Description: This type of user will create events of any type in the system.

* Reader:
> * Entity Type: User
> * Description: This type of user will be able to read (show) 'happening' events.

* System:
> * Entity Type: System to be developed
> * Description: The system abstracts described behaviors for the event types mentioned above: Information and Task.

## Use Cases

<img width="560" height="450" alt="image" src="https://github.com/user-attachments/assets/1ba0c99e-b953-456b-8363-8e83874dad18" />

Let's describe the Use Cases diagram:

* Users:
> * Scheduler:
> > * Description: This user type will create events of any type in the system.

> * Reader:
> > * Description: This user type will be able to read (show) 'happening' events.

* Use Cases:
> * Schedule an Event
> > The Check this wiki for details on this
> * Get Scheduled events
> * Acknowledge 'TASK' Events

## Class Diagram
<img width="880" height="880" alt="image" src="https://github.com/user-attachments/assets/e79980ac-ea28-47a3-887d-93ecd7537608" />

