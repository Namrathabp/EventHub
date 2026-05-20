## EVENTHUB ##

EventHub is a backend RESTful API designed to handle simplified event scheduling and transaction-safe seat ticketing management. 
Built with Django REST Framework (DRF) and backed by a PostgreSQL database instance running rootless in Podman within a WSL environment.

## HOW TO RUN THE PROJECT LOCALLY ##
## PREREQUISITES (you can use the local host set up aswell)
*WSL (Windows Subsystem for Linux)
*Podman installed and initialized inside WSL (You can use Docker aswell)
*Python 3.12+

## STEPS TO SET UP THE PROJECT ##
1. CLONE THE REPOSITORY
   ```bash
   git clone https://github.com/Namrathabp/EventHub/new
   cd eventhub_project
2. CREATE AND ACTIVATE THE REPOSITORY
   python3 -m venv venv             #As we are inside Linux, do not use .venv to create virtual env because, linux will hide the .files
   source venv/bin/activate
3. INSTALL DEPENDENCIES
   pip install -r requirements.txt
4. CREATE A POSTGRES DATABASE VIA PODMAN  (you can use Docker aswell)
   podman run -d \
  --name eventhub-db \
  -e POSTGRES_DB=eventhub \
  -e POSTGRES_USER=eventhub_user \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -p 5432:5432 \
  docker.io/library/postgres:15
5. RUN MIGRATIONS
   python manage.py migrate
6. START THE APP
   python manage.py runserver


## API ENDPOINTS TO TEST ##
## EVENT ENDPOINTS
| METHOD |    PATH                     |      DESCRIPTION        |
| GET    |/api/events/                 | List all the Events     |
| POST   |/api/events/                 | Create a Event          |
| GET    |/api/events/{id}/            | Get event by ID         |
| PUT    |/api/events/{id}/            | Update the event by ID  |
| DELETE |/api/events/{id}/            | Delete event by ID      |
| GET    |/api/events/?status=upcoming | List upcoming events    |
| GET    |/api/events/?venue=mumbai    | List events at mumbai   | 

## RESERVATIONS ENDPOINTS
| METHOD |    PATH                       |      DESCRIPTION         |
| GET    |/api/reservations/             | List all the reservations|
| POST   |/api/reservations/             | Create reservation       |
| GET    |/api/reservations/{id}/        | Get single reservation   |
| GET    |/api/reservations/?event_id=1/ | Filter by event ID       |
| POST   |/api/reservations/{id}/cancel/ | Delete event by ID       |

## API ENDPOINTS TEST RESULTS ##
## EVENT ENDPOINTS
* Event is created - POST - 201 Created
  <img width="940" height="709" alt="image" src="https://github.com/user-attachments/assets/31820c27-57b5-4e11-9270-20e21416307a" />

* Get list of Events by status - GET - 200 OK
  <img width="940" height="731" alt="image" src="https://github.com/user-attachments/assets/7c4d4c11-1093-4ff2-9c6c-1296c0135454" />

## RESERVATION ENDPOINTS
* Booking the seats - POST - 201 Created
  <img width="940" height="727" alt="image" src="https://github.com/user-attachments/assets/79d2aad1-2080-43e3-9e62-1ce9f20a41c4" />

* Avoiding Overbooking the seats (more than 6 at once) - POST - 404 Error
  <img width="940" height="730" alt="image" src="https://github.com/user-attachments/assets/cfcbb281-60b4-436f-bca4-16951271c186" />

* Cancelling the reservation - POST - 200 OK
  <img width="940" height="722" alt="image" src="https://github.com/user-attachments/assets/c5c5e848-0db9-43a4-92f2-28132092d509" />

* Listing all the reservations by event ID - GET - 200 OK
  <img width="940" height="715" alt="image" src="https://github.com/user-attachments/assets/5652180b-abc4-4719-b4ad-972aaaac90e9" />

* Listing all the reservations - GET - 200 OK
  <img width="940" height="727" alt="image" src="https://github.com/user-attachments/assets/81b2117c-eddb-4e32-966a-5888c0fc5213" />

* Trying to cancel the already once cancelled reservations - 400 BAD REQUEST
  <img width="940" height="739" alt="image" src="https://github.com/user-attachments/assets/6b48d317-83d2-4f5a-985c-c5dde3832151" />

## IMPORTANT DESIGN DECISION MADE ##
A reservation record cannot enter the database unless the seat inventory successfully updates concurrently. 
This eliminates data-sync errors between models during basic platform usage.





 



