# Architectural Tactics for Availability

## Exception Handling

In the frontend, every time we make a POST request with Axiom, we ensure the frontend doesn't crash if the response isn't successful.

```javascript
axios
    .post('http://localhost:8000/triage/triage-tickets', data)
    .then(response => {
        setMessage(response.data.message);
        const { symptoms } = response.data;
        // Redirect to homepage using navigate
        navigate('/patientWaiting'); // Replace '/' with the homepage URL if needed
    })
    .catch(error => {
        console.error(error);
        setMessage(error.response?.data?.detail || 'Error registering. Please try again.');
    });
```
### Checklist
* Does the component request correctly for valid requests?
* Does the component handle exceptions for invalid requests?

### Testing
1. In Enter Virtual Triage, submit a ticket as normal. Request works as normal.
2. In `EnterVirtualTriage.js`, in the address field of the axiom post request in `handleEnter()`, and change to `http://localbadhost:8000/triage/triage-tickets`. Submit a ticket as normal. Request is denied, error message "Error registering. Please try again." is issued.

## Graceful Degradation

In the frontend, when the user enters invalid information, they are informed via error message that they've entered the wrong input without breaking the application.

### Checklist
* Does the form allow correct inputs?
* Does the form gracefully handle incorrect inputs?

### Testing
1. In the register form, enter correct inputs for each field. When submitting, the form is accepted.
2. In the register form, enter incorrect inputs for email and birthday. When submitting, the form displays error messages for the email and birthday fields.

## Sanity Checking
https://react-bootstrap.netlify.app/docs/forms/form-control/

## Shadow

In our database hosting service, MongoDB Compass, we maintain replica sets of the data. The database cluster has a primary node and two secondary nodes. The primary node fields read and write calls from our API, and the secondary nodes remain ready to switchover in the event of a failure. The nodes communicate via heartbeat to maintain connectivity.

<img width="1159" alt="shadow example" src="https://github.com/user-attachments/assets/37779cdf-c81e-44f8-9d8c-2ecef5b46d55">


### Checklist
* Are the nodes synchronized?
* Are the nodes consistent?
* Are the nodes maintaining communication?
* Do the nodes failover successfully?
* Do the nodes failover consistently and quickly enough?

### Testing
1. Issue `r.status()` in the mongosh terminal to check if the each member is working properly. Each member should have a health value of `1`. One member should have `stateStr: PRIMARY`, and the other two should have `stateStr: SECONDARY`.
2. In the terminal, issue`db.ShutdownServer()`. This shuts down the primary node. Issue `r.status()` to confirm.
3. Attempt to register from mr_ed web app. The API call to the database works despite the primary node being down.
4. Restart mongoDB service with `sudo systemctl start mongod` in the terminal to restore default system state.

## Transactions

When sending HTTP requests, the system uses Cross-Origin Resource Sharing (CORS) when sending requests. This service restricts access to the API to certain endpoints. CORS prevents downtime by preventing malicious hosts from DDOSing our API.

### Checklist
* Can the allowed addresses access the API?
* Are unauthorized addresses denied access to the API?

### Testing
1. Issue a POST request from an accepted address. The request is authorized.
2. Issue a POST request from an unauthorized address. The request is declined.

# Design Patterns

## Decorator Pattern

The Decorator pattern allows behavior to be added to individual objects, dynamically, without affecting the behavior of other objects from the same class. In your project, this pattern is evident in the use of decorators in FastAPI.

### Example in FastAPI:

- **Route Decorators**: The `@router.get`, `@router.post`, `@router.put`, and `@router.delete` decorators in `triage_routes.py` add routing behavior to the functions they decorate.

```python
@router.get("/tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()
```

- **Middleware Decorators**: The `@app.middleware` decorator can be used to add middleware to the FastAPI application.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Observer Pattern

The Observer pattern is used to allow an object to notify other objects about changes in its state. In your project, this pattern is evident in the use of React's `useEffect` hook, which allows components to react to changes in state or props.

### Example in React:

- **useEffect Hook**: The `useEffect` hook in `NurseWaiting.js` observes changes in the component's state and performs side effects like data fetching.

```javascript
useEffect(() => {
  const fetchTickets = async () => {
    try {
      const response = await fetch('/api/triage-tickets');
      const data = await response.json();
      setTickets(data);
    } catch (error) {
      console.error('Error fetching tickets:', error);
    } finally {
      setLoading(false);
    }
  };

  fetchTickets();
}, []);
```

## Factory Pattern

The Factory pattern is used to create objects without specifying the exact class of object that will be created. In your project, this pattern is evident in the creation of `VTTicket` instances from the data fetched from the database.

### Example in FastAPI:

- **Creating VTTicket Instances**: The `VTTicket` model's constructor acts as a factory method to create instances of the model from the data returned by the database.

```python
async def get_tickets() -> List[VTTicket]:
    try:
        tickets = list(tickets_collection.find({}, {'_id': 0}))  # Exclude the MongoDB _id field
        return [VTTicket(**ticket) for ticket in tickets]
    except Exception as e:
        raise HTTPException(status_code=status.HTTP_500_INTERNAL_SERVER_ERROR, detail=str(e))
```

## Model-View-Controller (MVC) Pattern

The MVC pattern separates an application into three main components: Model, View, and Controller. This separation helps in organizing the code and promoting reusability and maintainability.

### Example in Your Project:

- **Model**: The `VTTicket` model in `VirtualTriage.py` defines the structure of the data.

```python
class VTTicket(BaseModel):
    ticketID: int
    userID: str
    ED: str
    consent: bool
    timestamp: str
    generalSymptoms: GeneralSymptoms
    respiratorySymptoms: RespiratorySymptoms
    gastrointestinalSymptoms: GastrointestinalSymptoms
    neurologicalSymptoms: NeurologicalSymptoms
    musculoskeletalSymptoms: MusculoskeletalSymptoms
    cardiovascularSymptoms: CardiovascularSymptoms
    skinSymptoms: SkinSymptoms
    psychologicalSymptoms: PsychologicalSymptoms
    substanceHabits: SubstanceHabits
    allergies: List[str]
    medications: List[str]
    durationOfSymptoms: str
    listAllergies: List[str]
    pastMedicalConditions: List[str]
```

- **View**: The `NurseWaiting.js` React component is responsible for rendering the user interface.

```javascript
const NurseWaiting = () => {
  const [tickets, setTickets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [selectedTicket, setSelectedTicket] = useState(null);

  useEffect(() => {
    const fetchTickets = async () => {
      try {
        const response = await fetch('/api/triage-tickets');
        const data = await response.json();
        setTickets(data);
      } catch (error) {
        console.error('Error fetching tickets:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchTickets();
  }, []);

  if (loading) {
    return <div>Loading...</div>;
  }

  if (selectedTicket) {
    return (
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
        <h1>Ticket Details</h1>
        <div style={{
          border: '1px solid #ccc',
          padding: '20px',
          borderRadius: '5px',
          backgroundColor: '#f9f9f9',
          width: '80%',
          textAlign: 'center',
          transition: 'transform 0.2s, background-color 0.2s',
        }}>
          <strong>User ID:</strong> {selectedTicket.userID || 'N/A'}
          <div><strong>Timestamp:</strong> {selectedTicket.timestamp}</div>
          <div><strong>Allergies:</strong> {selectedTicket.listAllergies?.join(', ') || 'None'}</div>
          <div><strong>Duration:</strong> {selectedTicket.durationOfSymptoms || 'N/A'}</div>
          
          <h3>Symptoms:</h3>
          <div>
            {Object.entries(selectedTicket).map(([key, value]) => {
              if (typeof value === 'object' && value !== null) {
                return (
                  <div key={key}>
                    <strong>{key}:</strong>
                    <ul>
                      {Object.entries(value).map(([symptom, hasSymptom]) => (
                        <li key={symptom}>{symptom}: {hasSymptom ? 'Yes' : 'No'}</li>
                      ))}
                    </ul>
                  </div>
                );
              }
              return null;
            })}
          </div>

          <button onClick={() => setSelectedTicket(null)} style={{ marginTop: '20px' }}>Back</button>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: '20px' }}>
      <h1 style={{ marginBottom: '20px' }}>Incoming Triage Tickets</h1>
      <div style={{ width: '80%', display: 'flex', flexDirection: 'column', gap: '10px' }}>
        {tickets.map(ticket => (
          <div key={ticket.ticketID} style={{
            border: '1px solid #ccc',
            padding: '10px',
            borderRadius: '5px',
            backgroundColor: '#f9f9f9',
            transition: 'transform 0.2s',
            cursor: 'pointer'
          }}
            onMouseEnter={(e) => {
              e.currentTarget.style.transform = 'scale(1.05)';
              e.currentTarget.style.boxShadow = '0 0 10px rgba(0, 0, 0, 0.1)';
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.transform = 'scale(1)';
              e.currentTarget.style.boxShadow = 'none';
            }}
            onClick={() => setSelectedTicket(ticket)}
          >
            <strong>User ID:</strong> {ticket.userID}
            <div><strong>Timestamp:</strong> {ticket.timestamp}</div>
            <div><strong>Allergies:</strong> {ticket.listAllergies?.join(', ') || 'None'}</div>
            <div><strong>Duration:</strong> {ticket.durationOfSymptoms || 'N/A'}</div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default NurseWaiting;
```

- **Controller**: The FastAPI routes in `triage_routes.py` handle the HTTP requests and interact with the data models.

```python
from fastapi import APIRouter, Depends
from models.VirtualTriage import VTTicket
from services.triage_service import get_tickets, create_ticket, update_ticket, delete_ticket
from typing import List

router = APIRouter()

@router.get("/tickets", response_model=List[VTTicket])
async def get_all_tickets():
    return await get_tickets()

@router.post("/tickets", response_model=VTTicket)
async def create_new_ticket(ticket: VTTicket):
    return await create_ticket(ticket)

@router.put("/tickets/{ticket_id}", response_model=VTTicket)
async def update_existing_ticket(ticket_id: int, ticket: VTTicket):
    return await update_ticket(ticket_id, ticket)

@router.delete("/tickets/{ticket_id}", response_model=dict)
async def delete_existing_ticket(ticket_id: int):
    return await delete_ticket(ticket_id)
```

ERICH PUT STATE PATTERN HERE:


# Design Diagrams

## Sequence Diagrams
### Create/Register Account
Account information was expanded to accurately reflect the patient being treated. Object interactions were updated to accurately reflect the communication between them.

### Enter Virtual Triage
Ticket information was slightly modified to reflect better object orientation.

# Contributions

Summarize the contributions made by each team member. (Point out the sections/parts each group member was "most responsible" for.)