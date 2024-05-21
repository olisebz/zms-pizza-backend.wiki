### 1. Erstelle ein neues Spring Boot Projekt
1. **Spring Initializr verwenden**
   - Gehe zu [Spring Initializr](https://start.spring.io/)
   - Wähle folgende Abhängigkeiten:
     - Spring Web
     - Spring Data JPA
     - H2 Database (oder eine andere Datenbank deiner Wahl)
     - Spring Security
   - Generiere und lade das Projekt herunter.

3. **Projektstruktur**
   - Entpacke das Projekt und öffne es in deiner bevorzugten IDE (z.B. IntelliJ IDEA oder Eclipse).

### 4. Erstelle das Datenmodell
1. **Kunden Entität**
   ```java
   @Entity
   public class Kunde {
       @Id
       @GeneratedValue(strategy = GenerationType.IDENTITY)
       private Long id;
       private String vorname;
       private String nachname;
       private String strasse;
       private String strasseNummer;
       private String telefonnummer;

       // Getter und Setter
   }
   ```

2. **Kunden Repository**
   ```java
   public interface KundeRepository extends JpaRepository<Kunde, Long> {
   }
   ```

### 4. Erstelle die Service-Schicht
1. **Kunde Service**
   ```java
   @Service
   public class KundeService {
       @Autowired
       private KundeRepository kundeRepository;

       public List<Kunde> getAllKunden() {
           return kundeRepository.findAll();
       }

       public Kunde getKundeById(Long id) {
           return kundeRepository.findById(id).orElseThrow(() -> new ResourceNotFoundException("Kunde nicht gefunden"));
       }

       public Kunde createKunde(Kunde kunde) {
           return kundeRepository.save(kunde);
       }

       public Kunde updateKunde(Long id, Kunde kundeDetails) {
           Kunde kunde = getKundeById(id);
           kunde.setVorname(kundeDetails.getVorname());
           kunde.setNachname(kundeDetails.getNachname());
           kunde.setStrasse(kundeDetails.getStrasse());
           kunde.setStrasseNummer(kundeDetails.getStrasseNummer());
           kunde.setTelefonnummer(kundeDetails.getTelefonnummer());
           return kundeRepository.save(kunde);
       }

       public void deleteKunde(Long id) {
           Kunde kunde = getKundeById(id);
           kundeRepository.delete(kunde);
       }
   }
   ```

### 5. Erstelle die Controller-Schicht
1. **Kunde Controller**
   ```java
   @RestController
   @RequestMapping("/api/kunden")
   public class KundeController {
       @Autowired
       private KundeService kundeService;

       @GetMapping
       public List<Kunde> getAllKunden() {
           return kundeService.getAllKunden();
       }

       @GetMapping("/{id}")
       public ResponseEntity<Kunde> getKundeById(@PathVariable Long id) {
           return ResponseEntity.ok(kundeService.getKundeById(id));
       }

       @PostMapping
       public Kunde createKunde(@RequestBody Kunde kunde) {
           return kundeService.createKunde(kunde);
       }

       @PutMapping("/{id}")
       public ResponseEntity<Kunde> updateKunde(@PathVariable Long id, @RequestBody Kunde kundeDetails) {
           return ResponseEntity.ok(kundeService.updateKunde(id, kundeDetails));
       }

       @DeleteMapping("/{id}")
       public ResponseEntity<Void> deleteKunde(@PathVariable Long id) {
           kundeService.deleteKunde(id);
           return ResponseEntity.noContent().build();
       }
   }
   ```

### 6. Sicherheit mit Spring Security
1. **Konfiguriere Spring Security**
   - Erstelle eine Klasse `SecurityConfig`:
   ```java
   @Configuration
   @EnableWebSecurity
   public class SecurityConfig extends WebSecurityConfigurerAdapter {

       @Override
       protected void configure(HttpSecurity http) throws Exception {
           http.csrf().disable()
               .authorizeRequests()
               .antMatchers("/api/kunden/**").hasRole("ADMIN")
               .anyRequest().authenticated()
               .and()
               .formLogin().permitAll()
               .and()
               .logout().permitAll();
       }

       @Override
       protected void configure(AuthenticationManagerBuilder auth) throws Exception {
           auth.inMemoryAuthentication()
               .withUser("admin").password("{noop}password").roles("ADMIN")
               .and()
               .withUser("user").password("{noop}password").roles("USER");
       }
   }
   ```

### 7. Frontend mit React.js erstellen
1. **Initialisiere das React-Projekt**
   ```bash
   npx create-react-app kunden-app
   cd kunden-app
   ```

2. **Installiere Axios für HTTP-Anfragen**
   ```bash
   npm install axios
   ```

3. **Erstelle Komponenten**
   - **Kundenliste anzeigen**
   - **Kunde erstellen**
   - **Kunde bearbeiten**
   - **Kunde löschen**

4. **Beispiel einer Komponente zum Anzeigen von Kunden**
   ```jsx
   import React, { useEffect, useState } from 'react';
   import axios from 'axios';

   const KundenListe = () => {
       const [kunden, setKunden] = useState([]);

       useEffect(() => {
           axios.get('/api/kunden')
               .then(response => {
                   setKunden(response.data);
               })
               .catch(error => {
                   console.error('Es gab einen Fehler!', error);
               });
       }, []);

       return (
           <div>
               <h2>Kunden Liste</h2>
               <ul>
                   {kunden.map(kunde => (
                       <li key={kunde.id}>{kunde.vorname} {kunde.nachname}</li>
                   ))}
               </ul>
           </div>
       );
   }

   export default KundenListe;
   ```

5. **Frontend-Routing einrichten**
   - Verwende `react-router-dom` für das Routing:
   ```bash
   npm install react-router-dom
   ```

6. **Haupt App Komponente**
   ```jsx
   import React from 'react';
   import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
   import KundenListe from './components/KundenListe';
   import KundeErstellen from './components/KundeErstellen';
   import KundeBearbeiten from './components/KundeBearbeiten';

   const App = () => {
       return (
           <Router>
               <div>
                   <Switch>
                       <Route path="/" exact component={KundenListe} />
                       <Route path="/kunden/erstellen" component={KundeErstellen} />
                       <Route path="/kunden/bearbeiten/:id" component={KundeBearbeiten} />
                   </Switch>
               </div>
           </Router>
       );
   }

   export default App;
   ```

### 8. Verbinde das Frontend mit dem Backend
1. **Proxy in `package.json` einrichten**
   - Füge den Proxy hinzu, damit React-Anfragen an das Spring Boot Backend weitergeleitet werden:
   ```json
   "proxy": "http://localhost:8080"
   ```

### 9. Testing und Deployment
1. **Testen der Applikation**
   - Teste alle CRUD-Operationen sowohl im Backend als auch im Frontend.

2. **Deployment**
   - Bereite die Anwendung für das Deployment vor.
   - Verwende Tools wie Docker oder Heroku, um die Anwendung zu deployen.

Diese Schritte sollten dir helfen, eine vollständige CRUD-Anwendung mit Java Spring Boot und React.js zu erstellen. Bei Fragen oder Problemen kannst du immer spezifische Aspekte weiter erforschen oder fragen!