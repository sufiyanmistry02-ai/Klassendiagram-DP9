```mermaid
classDiagram
  class Gebruiker {
    +gebruiker_id: int
    +naam: string
    +ticketnummer: string
    +maakReisplan(): Reisplan
    +bekijkReisplan(): void
    +scanQRCode(qr_waarde: string): bool
  }

  class Reisplan {
    +plan_id: int
    +datum_tijd_aanmaak: datetime
    +gebruiker_id: int
    +voegAttractieToe(attractie_id: int): void
    +verwijderAttractie(attractie_id: int): void
    +genereerQRCode(): QRCode
    +toonReisplan(): void
  }

  class QRCode {
    +code_id: int
    +plan_id: int
    +actief_vanaf: datetime
    +geldig_tot: datetime
    +qr_waarde: string
    +genereerCode(): string
    +controleerGeldigheid(): bool
    +toonCode(): void
  }

  class Attractie {
    +attractie_id: int
    +naam: string
    +wachttijd_minuten: int
    +getWachttijd(): int
    +updateWachttijd(nieuweTijd: int): void
  }

  class ReisplanAttractie {
    +plan_id: int
    +attractie_id: int
    +volgorde: int
    +wijzigVolgorde(nieuweVolgorde: int): void
  }

  Gebruiker "1" -- "0..*" Reisplan
  Reisplan   "1" -- "1"     QRCode
  Reisplan   "1" -- "0..*"  ReisplanAttractie
  Attractie  "1" -- "0..*"  ReisplanAttractie
