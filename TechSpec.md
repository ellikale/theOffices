# Campi — Tech Spec

## Summary
Campi is a map-first campus utility app for Harvard-Westlake Upper School that merges:
1) Teacher drop-in availability
2) Study space reservations
3) Parking coordination
All interactions begin from an interactive campus map with tappable zones.

## Roles
- Student: view teacher statuses, reserve spaces, parking check-in/out, tandem chat
- Teacher/Faculty: clock in/out/busy for availability, (optional) approve classrooms
- Admin (future): directory + map editing + analytics

## Core UX: Map-First
Home screen is the campus map.
Tap a zone -> bottom sheet opens for the relevant module:
- Offices zone -> teacher statuses
- Study zone -> available spaces + reserve
- Parking zone -> occupancy + check-in/out + notes/chat

## Data Model (Collections)
- users/{userId}
- teacherStatuses/{teacherId}
- spaces/{spaceId}
- reservations/{reservationId}
- parkingLots/{lotId}
- parkingCheckIns/{checkInId}
- lotNotes/{noteId}
- tandemThreads/{threadId}
- messages/{messageId}
- campusMap/current

## Key Classes
(Reference the exported UML diagram in FigJam)
- Domain: User, TeacherStatus, Space, Reservation, ParkingLot, ...
- Repos: UserRepo, SpaceRepo, ReservationRepo, ...
- Services: OfficesService, StudySpaceService, ParkingService, ...
- Cloud Functions: AutoReleaseFunction, TeacherReminderFunction, ...
- UI: MapHomeScreen, BottomSheetPanel, ...

## Fairness & Safety Rules
- One active reservation per user
- Auto-release if no check-in within grace window
- Reservation suspensions for violations
- Teacher status staleness reminders
- School-auth-only access (Firebase Auth + domain enforcement)

## Realtime
- Teacher statuses: live listeners
- Space availability: driven by reservation + check-in events
- Parking occupancy: derived from check-in/out events

## Tech Stack
- Frontend: React Native (or React Web)
- Backend: Firebase Auth + Firestore
- Cloud Functions: reminders, auto-release, approvals, aggregation
- Map: Mapbox or MVP custom SVG

## Appendix
- Link to FigJam UML export: https://www.figma.com/board/E6leWFVBRGfkHOwt5Kz67H/Campi-Tech-Spec?node-id=0-1&t=G2vPiJRJIlwzR2Br-1 
