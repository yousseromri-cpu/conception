
@startuml
left to right direction

actor "ResponsableEntreprise" as RE
actor "Employé" as E
actor "Merchant" as M

rectangle "LunchPay" {
  usecase "Se connecter" as UC1
  usecase "Gérer employés (CRUD)" as UC2
  usecase "Recharger wallet" as UC3
  usecase "Consulter stats / transactions" as UC4

  usecase "Consulter solde" as UC5
  usecase "Payer (simulation)" as UC6
  usecase "Consulter historique" as UC7

  usecase "Gérer offres (optionnel)" as UC8
  usecase "Consulter paiements reçus (optionnel)" as UC9
}

RE --> UC1
RE --> UC2
RE --> UC3
RE --> UC4

E --> UC1
E --> UC5
E --> UC6
E --> UC7

M --> UC8
M --> UC9
@enduml
@startuml
actor Utilisateur
participant "App (Web/Mobile)" as App
participant "API LunchPay" as API
database "DB" as DB

Utilisateur -> App: Saisir email/password
App -> API: POST /auth/login
API -> DB: SELECT user WHERE email=...
DB --> API: user + passwordHash
API --> App: 200 OK + JWT token
App --> Utilisateur: Connexion réussie
@enduml
@startuml
actor ResponsableEntreprise as RE
participant "Web Dashboard" as Web
participant "API LunchPay" as API
database "DB" as DB

RE -> Web: Saisir employé + montant
Web -> API: POST /wallet/topup {employeId, montant}
API -> DB: SELECT wallet WHERE employeId=...
DB --> API: wallet
API -> DB: UPDATE wallet.balance += montant
API -> DB: INSERT transaction(type=TOPUP, montant, walletId)
API --> Web: 200 OK + transaction
Web --> RE: Recharge effectuée
@enduml

