Our GTFS implementation considers a mapping towards DayType, DayTypeAssignment and UicOperatingPeriod. This allows for a single DayType to facilitate calendars.txt via DaysOfWeek, and calendar_dates.txt via ValidDayBits. In addition we are able to do a transitive conversion via a positive DayTypeAssignment (IsAvailable=True) and a negative DayTypeAssignment (IsAvailable=False).

```mermaid
classDiagram
  direction LR
  note for DayType "Analogue to GTFS service_id"
  class DayType {
    -id : str
  }
  class DayTypeAssignment{
    -id : str
    -DayTypeRef: DayType
    -UicOperatingPeriodRef: UicOperatingPeriod
    -IsAvailable: bool
  }
  note for UicOperatingPeriod "FromDate, ToDate, DaysOfWeek can be used as calendar.txt"
  note for UicOperatingPeriod "ValidDayBits can be used as calendar_dates.txt"

  class UicOperatingPeriod{
    -id : str
    -FromDate: Date
    -ToDate: Date
    -DaysOfWeek: list[DayTypeEnumeration]
    -ValidDayBits : bitstring
  }
  DayTypeAssignment "N" -- "1" DayType
  DayTypeAssignment "N" -- "1" UicOperatingPeriod
```