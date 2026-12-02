SET 1 - Fitness Club Membership Desk

Project structure:
src/
  club/
    model/
      Membership.java
      BasicMembership.java
      PremiumMembership.java
      Freezable.java
      InvalidDurationException.java
      FreezeLimitException.java
    app/
      Main.java

How to run:
1. Open the project in Eclipse, IntelliJ IDEA, or NetBeans.
2. Keep the package names exactly as shown.
3. Run club.app.Main.

Expected output:
Created: FC001 Asha BASIC 3 month(s) Rs. 3000.00
Created: FC002 Ravi BASIC 1 month(s) Rs. 1000.00
Created: FC003 Meera PREMIUM 6 month(s) Rs. 13500.00
Created: FC004 Karan PREMIUM 12 month(s) Rs. 27000.00
Rejected: Invalid duration: 0 (allowed 1 to 24)
Meera: frozen 20 day(s)
Meera: Freeze limit exceeded: only 10 day(s) left
Karan: frozen 30 day(s)
Asha: freezing not available for BASIC
Memberships created: 4
Total fees: Rs. 44500.00
