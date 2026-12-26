# HVAC Cooling Fault that took The Entire Data Centre Down

*Muhammad Sadique · Lead Infrastructure Engineer*

> [!NOTE]
> This case study describes production work in a large government data centre. The site, dates, equipment brands and people are left out. The alarm counts, voltages and fuel figures are the real ones.

> [!IMPORTANT]
> **The risk.** Every running cooling unit stopped at the same moment, again and again. Once, it took the entire data centre down.
>
> **The cause.** An AVR (Automatic Voltage Regulator) was set about 10 volts too low. It never raised an alarm.
>
> **The saving.** Generator running time fell from 694 hours in the year before the fix to 186 hours in the year after it. That is 73 percent less, worth about PKR 5 million in diesel.

## At a glance

The table below gives the whole story in short form.

| | |
|---|---|
| **Symptom** | "Compressor Drive Fault" on every running cooling unit at the same moment, recurring over more than two years |
| **Effect** | The Data Centre Server Room heated up. Above 25 °C a hooter called the facility staff |
| **Workaround** | Start the backup generator and cut off the utility power by hand, more than 10 times a day at the worst |
| **First suspect** | The utility power |
| **Root cause** | The AVR (Automatic Voltage Regulator) in the utility path, set about 10 volts too low |
| **Fix** | A corrected output setting on the AVR |
| **Alarms** | From 15,530 in the worst month to 560 in the next |
| **Saving** | About PKR 5 million in diesel in one year |

## Why this fault mattered

Servers turn almost all the power they use into heat. The **HVAC (heating, ventilation and air conditioning)** system has to carry that heat away every second. If it stops, the Data Centre Server Room warms up within minutes and the servers shut down to protect themselves.

One failed cooling unit is a routine repair. This fault was different, because it stopped every running unit together. Once, it took the entire data centre down. The rest of the time, people kept the servers alive by hand.

So the job had two parts. Find out why healthy machines were failing together, and remove the cause so that nobody had to step in by hand again.

## The idea: one server room, one cooling group, one power path

Three things explain this fault: how the air moves, how the cooling units share the work and where their power comes from. The picture puts them side by side. The power layout is on the left. The Data Centre Server Room, with its racks and 6 cooling units, is on the right.

![The power layout and the Data Centre Server Room side by side. On the left, utility power flows from two 11 kV feeders through the VCBs, the transformer, the AVR and the ATS, with two backup generators joining at the ATS. On the right, two rows of racks with six cooling units standing between them, and a temperature gauge in its normal range](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-server-room-and-power-layout.png)

### How the air moves

The racks stand in two rows, back to back. Servers pull cold air in at the front and push hot air out at the back, so all the hot air lands in the aisle between the rows. That aisle is closed off with doors and a roof. This is a **hot aisle containment system (HACS)**, and its purpose is to stop hot air mixing with cold air.

The cooling units stand in the rows, between the racks. These are **in-row cooling units**. Each one draws hot air from the closed aisle, cools it and sends it back to the front of the racks.

### How the units share the work

There are 6 units and they run as one **cooling group**. The group works out how much heat has to be removed, which is the **group demand**, and then decides how much each unit should contribute. One unit's share is its **unit cool output**. All the shares together are the **group cool output**.

Most of the time 3 or 4 of the 6 units were running. Sometimes all 6 were. A unit showing zero output was healthy. The group had simply decided it was not needed.

<details>
<summary><b>Read more: Why this is different from having a spare</b></summary>

It is easy to picture cooling units as a main and a spare, where the second one starts when the first one stops. A cooling group does not work like that.

1. Every unit reports to the same group logic.
2. The logic compares the demand of the Data Centre Server Room with the output the group is giving.
3. If demand rises, it raises the output of the running units or brings in another one.
4. If demand falls, it lowers the output and can hold a unit at zero.

So what changes through the day is how much each unit contributes. If one unit fails, the group still has demand to meet, and the other units give more.

This covers the failure of one unit. It does not cover a cause that all the units share. When every running unit trips at once, the group output falls to zero. Any unit the group calls up next is fed from the same supply.

Why it matters: count what your redundant devices have in common before you count the devices.

</details>

### Where the power comes from

Follow the arrow in the picture from left to right.

1. Two 11 kV **feeders** bring the utility power in. One is live and the other stands ready.
2. The **VCBs (Vacuum Circuit Breakers)** switch the feeders on and off.
3. The **transformer** steps the voltage down.
4. The **AVR (Automatic Voltage Regulator)** holds the voltage steady, because the utility supply moves up and down through the day.
5. The **ATS (Automatic Transfer Switch)** chooses between the utility and the backup generators.

After the ATS, the power goes to the cooling units and to the **UPS**, the battery system that feeds the servers.

One detail matters more than the rest. This AVR sits only in the utility path. Each backup generator, or **genset**, has its own AVR built in. That is why Genset-I and Genset-II join later, at the ATS.

## What happened, step by step

Every event followed the same 7 steps. The animation shows them in order, on a day when all 6 cooling units were running. The list below explains each step.

![Animation of the fault in seven steps. Utility power flows and the cooling units run. All cooling units show Compressor Drive Fault at the same moment. The temperature in the Data Centre Server Room rises above 25 degrees. The backup generators start. The utility power is cut off. The cooling units run again. The temperature returns to normal](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-animation-the-fault.gif)

1. **Utility power.** The Data Centre Server Room ran normally on utility power.
2. **Compressor alarm.** Every cooling unit that was running showed "Compressor Drive Fault" at the same moment. The **compressor drive** is the electronic part that runs the compressor inside a cooling unit.
3. **Temperature rising.** The group cool output fell to zero and the Data Centre Server Room began to heat up. Above 25 °C an external alarm sounded. This was a **hooter**, and it was the signal for the facility staff.
4. **Backup genset start.** The staff started the backup generator.
5. **Utility power cut-off.** They cut off the utility power by hand.
6. **Cooling units run again.** On generator power the faults cleared.
7. **Temperature back to normal.** The Data Centre Server Room cooled down.

Back on utility power, the fault returned. At the worst this happened more than 10 times a day. Generator hours went up, and the diesel bill went up with them.

The chart shows how the alarms grew. For two summers they peaked at 6,780 and 6,160 a month. Then the problem stopped being seasonal. One winter month reached 10,000, and the worst month reached 15,530.

![Bar chart of cooling alarms per month over 27 months, with summer peaks near 6,800 and 6,200, a winter month of 10,000, a worst month of 15,530 and 560 in the month after the fix](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-monthly-alarms.png)

The fuel followed the alarms. In the 6 months before the fix, the 3 months with 10,000 alarms or more used between 2,871 and 6,924 litres of diesel each. The 3 quieter months used less than 1,000 litres each.

## The first suspect: the utility power

Compressor drives do fail, but they fail one at a time. Here every running unit raised the same alarm at the same moment. That points at something they share, and the most obvious thing they share is their power. So the investigation turned to the utility supply.

There was evidence for it too. A power meter on the incoming supply kept raising low-frequency alarms. The maintenance vendor read it the same way, and the utility was asked for a steadier supply. The fault carried on.

I then compared the times of those alarms with the outages. They matched. The meter raised its alarm when the utility had cut the supply, usually for a planned outage. It was reporting a supply that was switched off. The frequency of the live supply was normal.

<details>
<summary><b>Read more: Why a dead supply looks like a low-frequency fault</b></summary>

Frequency is how many times a second the supply voltage repeats its wave. On this supply it should be 50 times a second, or 50 Hz.

1. The meter times the wave to work out the frequency.
2. When the supply is cut there is no wave, so the meter has nothing to time and reads zero.
3. The alarm rule asks one question: is the reading below the lower limit?
4. Zero is below every lower limit, so the rule raises "low frequency".

The rule did what it was set to do. The name of the alarm was the misleading part, because it described one possible reason for a low reading.

You can tell the two cases apart by looking at the voltage at the same moment. If the frequency is low and the voltage is normal, the supply has a frequency problem. If both are at zero, the supply is off.

Why it matters: monitoring systems do this in every field. A server that is powered off can alarm as "low memory" or "no traffic". Check whether the thing being measured was there at all.

</details>

The group alarm had pointed in the right direction, which was power. The faulty part was further along the path, inside the building.

## Ruling things out, one at a time

With the frequency question answered, each part of the path could be tested on its own. The table shows the tests in order.

| Suspect | Test | Result |
|---|---|---|
| Utility voltage and frequency | Checked during live fault events | Both normal |
| The incoming feeder | Load moved to the second feeder | Fault persisted |
| The transformer | Tapping adjusted by the utility's engineers, which changes the voltage it delivers | Fault persisted |
| The AVR (Automatic Voltage Regulator) | Bypassed for a trial | Faults stopped |

The first two tests placed the fault inside the facility. The third gave the clue that led to the fourth.

One night after the tapping change, my technician reported another trip, and this one was caused by high voltage. He suggested taking the AVR out of the circuit and running without it. It was a good call, and it is where the answer came from.

![The same power layout after the tests. The utility supply, the second feeder and the transformer are ticked. The AVR is marked in red as the cause, a green line shows the bypass around it, and the cooling units run normally](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-tested-one-part-at-a-time.png)

The layout also explains the workaround. Generator power joins at the ATS, after the AVR, so starting the generator took the faulty part out of the circuit. That kept the Data Centre Server Room cool and hid the cause at the same time.

## What the voltage trend showed

The monitoring platform for the facility, called **data centre infrastructure management (DCIM)**, had been recording the voltage at the UPS input all along. The UPS sits after the AVR, so on utility power this reading shows what the AVR delivers.

The supply sat at about 220 volts per phase, day after day. It should have been about 230. It was steady, so it did not look like a fault. It was simply low.

The trend also showed short drops to zero, which looked far more dramatic. Those were interruptions in the supply, the same kind of event that had misled the power meter. Two more came after the fix, on days when the alarms stayed near their lowest.

### Hidden in plain sight

This is the most complicated fault I have worked on, and the reason is how small it was. The AVR raised no alarm, because by its own measure it was doing its job. The voltage reaching the UPS and the cooling units was low but still inside the permitted range, so nothing after it raised an alarm for low voltage either.

Two alarms could be seen, and both led away from the cause. The power meter pointed at the utility. The cooling units pointed at themselves. The device at fault said nothing.

<details>
<summary><b>Read more: How a small voltage shortfall can stop a compressor drive</b></summary>

A compressor drive changes the incoming supply in two stages, and the first stage is where low voltage hurts.

1. The drive turns the incoming AC supply into DC and stores it in capacitors. This store is called the **DC bus**.
2. It then builds its own AC from the DC bus to run the compressor at the speed it wants.
3. The DC bus follows the supply. If the supply is low, the bus is low.
4. The compressor still needs the same power, so the drive draws more current to make up for it.
5. To protect itself, the drive trips if the bus falls below a set level or the current rises above one.

A supply that sits 10 volts low has already used up part of the margin. A short dip that would pass unnoticed at 230 volts can cross the trip level at 220. Every drive fed from the same point sees that dip at the same moment, so they trip together.

This is how drives behave in general. The records from this case show the supply voltage and the alarms, and they do not include a measurement from inside a drive.

Why it matters: "within limits" describes a steady reading. It says nothing about how much room is left for the next dip.

</details>

## The test and the fix

First came a trial. The AVR was bypassed from one afternoon to the next morning. The raw utility supply came in higher, mostly between 235 and 248 volts, and the faults stopped while the cooling units ran on it. The trial covered only part of two days, so the daily count fell without collapsing.

The proof came when the bypass ran continuously. Alarms went from 426 on the last day with the AVR in the path to 49 on the next.

A bypass is a test. The raw supply moves with the grid, and an AVR is there to protect equipment from exactly that. So we corrected its output setting by about 10 volts and put it back into service.

![Animation of the test and the fix. With the AVR giving 220 volts, all cooling units are in fault. With the AVR bypassed, the faults stop. With the AVR corrected to 230 volts and back in the path, the cooling units run normally](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-animation-the-fix.gif)

The next chart puts the voltage and the daily alarms on the same timeline. The alarms fall when the voltage comes up, and they stay down.

![Two aligned charts over three weeks. Voltage at the UPS input sits near 220 volts, rises and varies during the bypass, then settles near 230 volts after the correction. Daily cooling alarms fall from hundreds a day to a few dozen or fewer at the same point](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-voltage-and-alarms.png)

## Results

The first table compares the month before the fix with the month after it.

| Measure | Before | After |
|---|---|---|
| Alarms in the month | 15,530 | 560 |
| Alarms in the same month a year earlier | 6,160 | 560 |
| Alarms per day | 144 to 852 | 2 to 62, over the next 8 weeks |
| Diesel in the month | 6,924 litres | 584 litres |

**The cooling settled.** The Data Centre Server Room went from several hundred alarms a day to a few dozen at most. The staff no longer had to rescue it with the generator, and the risk of losing the data centre to heat went with the fault.

**The saving held for the whole year.** One good month proves little, so I kept a fuel record with the generator's running hours and litres for every month. The second table compares full years.

| Twelve months | Generator hours |
|---|---|
| Two years before the fix | 293 |
| The year before the fix | 694 |
| The year after the fix | 186 |

That is 508 fewer hours and more than 70 percent less diesel, worth about PKR 5 million at the prices of the time. The year after was also lower than the year before the fault grew worse, so the saving was more than a bad year returning to normal.

![Bar chart comparing generator running hours for each of the twelve months before and after the fix, with the total falling from 694 hours to 186 hours](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/cooling-fault-generator-hours.png)

Some running hours remain in any year, because generators also cover utility outages and are test run.

## What I would tell someone doing the same

- **Ask what the failing things share.** The same fault on several machines at the same moment points at power, controls or network before it points at the machines.
- **An alarm is only a clue.** It does not always tell you the root cause. You still have to find the real problem and fix it.
- **Check what an alarm is really measuring.** A meter with no supply reads zero, and zero is below every limit.
- **Ask why the workaround works.** The fault never appeared on generator power. Whatever the generator skipped was the place to look.
- **Compare a value with what it should be.** A reading can sit inside its limits and still be the cause.
- **Put the protective devices on the suspect list.** The AVR was there to make the supply better, which is why it was easy to leave out.
- **Measure during the fault.** A supply that looks fine an hour later proves nothing.
- **Change one thing at a time.** Feeder, tapping and bypass were separate tests, so each result meant something.
- **Listen to the person on the night shift.** The suggestion that solved this came from the technician who was there when it tripped.

If I did it again, I would set 2 alerts from the first day. One for the voltage after the AVR, and one for several cooling units faulting within the same minute. Either would have pointed at the answer much sooner.

## Words used here

The table lists the terms from this case and what they mean in plain words.

| Term | Plain meaning |
|---|---|
| HVAC | Heating, ventilation and air conditioning. Here it means the cooling of the Data Centre Server Room |
| Hot aisle containment (HACS) | The aisle behind the racks is closed off so hot air cannot mix with cold air |
| In-row cooling unit | A cooling unit that stands in the row, between the racks |
| Cooling group | Several cooling units that share one demand and divide the work |
| Unit cool output | How much one unit is contributing. Zero means the group does not need it now |
| Compressor drive | The electronics that run the compressor and set its speed |
| VCB (Vacuum Circuit Breaker) | The breaker that switches an incoming feeder on and off |
| AVR (Automatic Voltage Regulator) | A device that holds the voltage steady when the supply moves |
| ATS (Automatic Transfer Switch) | The switch that chooses between utility and generator |
| Genset | Short for generator set. A diesel engine and a generator in one unit |
| Transformer tapping | A setting on the transformer that raises or lowers the voltage it delivers |
| DCIM | The platform that monitors power, cooling and temperature |

## Explain it back

**1. Why did the fault never appear on generator power?**

<details>
<summary><b>Model answer</b></summary>

The faulty AVR sat only in the utility path. A generator has its own AVR and joins after that point, at the ATS. Running on the generator took the faulty part out of the circuit.

</details>

**2. Six cooling units run as a group. Why did the group not save the Data Centre Server Room?**

<details>
<summary><b>Model answer</b></summary>

The group covers the loss of a single unit, because the others can give more output. Here every running unit tripped at the same moment on a supply they all shared. Any unit called up next would have been fed from the same supply.

</details>

**3. The voltage was inside its permitted range. How could it be the cause?**

<details>
<summary><b>Model answer</b></summary>

A permitted range says a steady value is acceptable. At about 220 volts the supply was 10 volts below where it should have been, so less margin was left. The test proved it: with the AVR bypassed the faults stopped, and with its setting corrected they stayed away.

</details>

## Skills

Root cause analysis by elimination · power quality · AVR (Automatic Voltage Regulator) · transformer tapping · UPS and DCIM trend analysis · in-row cooling and hot aisle containment · generator operations · fuel and cost tracking

---

*More write-ups: [the wiki index](https://github.com/git-muhammad-sadique-i987/projects/wiki/Welcome-to-My-GitHub-Wiki) · [portfolio](https://git-muhammad-sadique-i987.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/muhammad-sadique-i987/)*
