# Custom Fields: Capturing the Details That Matter in Your Trade

*By Sharafat Ali, CodeSol Technologies, Austin, TX.*

Every trade runs on details that a generic CRM was never built to hold. A plumber needs to know the water heater age, the shutoff location, and whether the home has a crawl space or a slab. An HVAC team needs the unit model, the filter size, and the last service date. A cleaner needs the gate code, the pets in the house, and which rooms are off limits. A salon needs the formula that worked last time, not just the date of the last appointment.

When those details have no proper place to live, they end up in the notes box. That works for a week. Then the notes box becomes a wall of text that nobody can search, filter, or trust. One person writes "2 ton unit, filter 16x25" and another writes "AC ok, filter changed" and a third writes nothing at all because the job ran late. The information was captured once and then buried. The next person on the job starts from zero and asks the customer questions the business should already know the answer to.

Custom fields fix that, but only when they are chosen well. A custom field is simply a named place on the customer, job, or property record for one specific detail: a date, a choice from a short list, a number, a yes or no. Done right, custom fields turn scattered notes into answers the whole team can find in seconds. Done badly, they turn every record into a forty question form that staff skip, rush, or fill with guesses. This guide is about the middle path: few enough fields that people actually complete them, specific enough that the answers change what the team does next.

## Start with decisions, not data

The most common mistake is building fields from a wish list. Someone sits down and lists everything it would be nice to know, and the list grows to sixty items before lunch. Most of those fields will never change a decision. They will sit empty, or half filled, and within a few months nobody will trust any of them.

Start from the other end. Ask what decisions your team makes every week, and what detail would make each decision faster or safer. Which customers are due for a service visit this month. Which jobs need a senior technician instead of a junior one. Which properties have access problems that add thirty minutes. Which customers should never be booked on a Friday afternoon. Each of those decisions points to one or two fields worth having. If a proposed field does not feed a decision, a reminder, a quote, or a report someone actually reads, it does not earn a place on the record.

A useful test is to finish this sentence for every field: "When this field says X, we will do Y." When the service due date is within thirty days, we call to rebook. When the access field says gate code required, dispatch sends the code with the job. When the equipment age passes ten years, the technician raises replacement options on the next visit. If you cannot finish the sentence, the field is decoration.

## The four kinds of fields most trades need

Most local businesses need the same four kinds of detail, whatever the trade. Naming them makes the first field list much easier to build.

First, property and equipment details. The facts about the place and the kit that stay true between visits: property type, equipment make and model, installation date, sizes, locations of shutoffs, panels, and access points. These fields save the most repeated questions, because customers are tired of describing their own house to every new face at the door.

Second, customer preferences. How this customer wants to be dealt with: preferred contact method, best time to call, who approves spending, whether they want a text on arrival, whether invoices go to a landlord, a spouse, or an office manager. Preferences are small fields with an outsized effect, because they are the difference between a business that feels attentive and one that feels generic.

Third, service state. Where things stand right now: last service date, next service due, warranty end date, open issue, parts on order. These are the fields that drive reminders and follow up, and they are the ones that pay for themselves, because a due date sitting in a proper date field can trigger a call list. A due date buried in a paragraph of notes triggers nothing.

Fourth, risk and access flags. The things that change how a job is staffed or priced: aggressive dog, tenant occupied, ladder work, permit required, payment on completion only. Flags work best as simple yes or no fields or short choices, because dispatch needs to see them at a glance, not read an essay before assigning the job.

## Choose the field type like it matters, because it does

The same detail can be captured well or badly depending on the field type. Free text is the easiest to create and the hardest to use. Ten people will write the same answer ten different ways, and then no filter, report, or reminder can rely on it. Free text still has a place, for genuinely open detail such as "anything else the technician should know." It is just a poor home for anything you plan to sort, count, or act on.

Short choice lists are the workhorse. Property type: house, apartment, condo, commercial. Access: key held, gate code, customer must be home, tenant lets us in. Payment terms: on completion, net 15, net 30, card on file. A choice list forces one shared language across the team, and that shared language is what makes reporting possible later. Keep the lists short. If a list needs more than about eight options, it is probably two fields pretending to be one.

Date fields should hold real dates, never text. "Spring" and "last year sometime" cannot drive a reminder. If the exact date is unknown, use the closest honest date and note that it is estimated, rather than leaving the field empty. An approximate date that triggers a call a month early is far more useful than a blank that triggers nothing.

Number fields should hold numbers only, with the unit in the field name: "Filter width (inches)" beats a text box containing "16 inches-ish." Yes or no fields suit flags. And where a detail repeats, such as several units at one property, the honest answer is a small related list of equipment records, each with its own fields, rather than fields named Unit 1, Unit 2, and Unit 3 that run out the day a customer adds a fourth.

## Where the field lives matters as much as what it holds

A detail about a person belongs on the contact record. A detail about a building belongs on the property record. A detail about one visit belongs on the job record. Mixing these up is how fields go stale. If the gate code sits on the customer record but the customer owns three rental properties, someone will eventually drive to the wrong gate with the wrong code.

The same logic applies to equipment. A water heater has its own age, model, and warranty. When it is replaced, the old record should close and a new one should open, so the history stays true. If equipment detail is squeezed onto the customer record, every replacement overwrites the past, and the team loses the very history that makes the next recommendation credible. This is the same thinking behind [keeping customer history in one timeline](https://codesoltech.github.io/keeping-customer-history-in-one-timeline.html): the record should show what happened, in order, without overwriting it.

If your CRM only gives you one record type, you can still respect the split with clear field groups: customer fields at the top, property fields in the middle, job fields at the bottom, each group labelled. It is not perfect, but it stops the worst confusion, and it shows you exactly where a better structure would help when you next review the system.

## Required fields: use them sparingly

Making a field required feels like quality control. Used too often, it becomes the reason staff type "n/a" and "123" into boxes just to save the record. Every required field is a small tax on every job, paid by the busiest people at the busiest moments, usually standing in a driveway with the next customer waiting.

Keep the required list very short: the details without which the next step cannot happen. A phone number. A property address. Perhaps the service type. Everything else can be strongly encouraged, prompted at the right moment, and checked in a weekly tidy instead of forced at the point of entry. A field that is ninety percent complete and honest is worth far more than a required field that is one hundred percent complete and full of filler.

Timing helps more than force. Ask for the equipment model when the technician is standing in front of the unit, not when the office books the call. Ask for the gate code when the job is confirmed, not on the first enquiry. Fields filled at the moment the answer is in front of someone are fields that get filled correctly.

## Naming fields so a new hire understands them

Field names are instructions. "Access notes" invites a paragraph. "Gate or door code" invites a code. "Service due" is vague. "Next service due date" is clear. Write names the way you would say them to a new team member on their first day, and add a one line hint under the field where the format matters, such as "Use the date on the unit label, not the install invoice."

Avoid internal shorthand in field names. The person who created the field knows what "HTG SYS AGE" means. Nobody hired next spring will. Clear names also protect you when a customer sees a form or a portal view of their own record. A record that reads plainly builds trust. A record full of codes and abbreviations makes customers wonder what else is being written about them.

## A starter set you can adapt this week

If you are starting from a blank CRM, resist the urge to design the perfect system. Start with a small set, use it for a month, and let real jobs show you what is missing. For many service businesses, a starter set looks like this: property type, access method, gate or door code, pets on site, equipment type, equipment model, install date, last service date, next service due date, warranty end date, preferred contact method, who approves spending, and payment terms.

That is thirteen fields. It is enough to drive rebooking calls, brief a technician before arrival, price access properly, and stop asking customers the same questions. Run it for a month and keep a simple list of every moment someone says "I wish the record told me this." Those moments, written down, are your second round of fields, and they will be better than anything designed in a meeting room.

Notice what is not in the starter set: anything collected just in case. There is no field for how the customer heard about you on the property record, because that belongs with the lead. There is no field for the technician's opinion of the customer, because opinions do not belong in a shared record at all. Every field has a job, and the job is visible.

**Quick check:** open ten customer records at random. For each custom field, count how many records have a real answer. Any field filled on fewer than half the records is either asked at the wrong moment, named unclearly, or not worth keeping. Fix the moment and the name first. Delete it only if it still sits empty.

## Keeping fields honest over time

Custom fields decay quietly. A choice list gains a new option that overlaps an old one. Two fields end up meaning the same thing because different people created them in different months. A field that mattered when the business did one kind of work stops mattering when the work changes, but it stays on the form, collecting blanks.

Once a quarter, spend thirty minutes reviewing the field list with the people who fill it in. Which fields do they actually use before a job. Which ones do they skip, and why. Which answers never match the choice list, so they end up in notes instead. Merge duplicates, retire dead fields, and add the one or two details the team keeps wishing for. Small regular reviews keep the record lean. Letting it grow untouched for two years is how a CRM becomes a form nobody trusts.

Retiring a field needs care. Export or archive its values before removing it, in case an old detail matters later, and tell the team what changed and where that detail lives now. A field that vanishes without explanation teaches staff that the record is unstable, and they go back to keeping the real information in notebooks and text messages.

## When custom fields are not enough

There is a point where the honest answer stops being another field. If your team needs equipment records with their own service history, properties linked to several contacts, or job forms that change shape depending on the trade, you are describing a data structure, not a settings page. Off the shelf CRMs handle the common shapes well. When your work keeps bending around the tool, that is the signal to look at [custom CRM and client portal work](https://www.codesoltech.com/services/custom-crm-client-portals/), where the records, fields, and forms are built around how your business actually runs instead of the other way round.

The reverse is also true. Plenty of businesses buy a powerful system and then drown it in fields before the team has the habits to feed it. Start small, prove the habit, then grow the structure. A short field list that the whole team completes beats a clever structure that only one person understands.

## A checklist for this week

1. **List your weekly decisions** and the one detail that would make each decision faster. Those details are your first fields.
2. **Sort each detail** into customer, property, equipment, or job, and put the field on that record.
3. **Use choice lists, real dates, and plain numbers** wherever you plan to filter, remind, or report.
4. **Keep required fields to the bare minimum** and ask for the rest at the moment the answer is in front of someone.
5. **Name fields plainly** and add a one line hint where the format matters.
6. **Review in a month:** count how many records actually fill each field, and fix, merge, or retire the empty ones.

Custom fields are not about collecting more information. They are about capturing the few details your trade runs on, in a shape the whole team can find, trust, and act on. Choose them from decisions, keep the list short, name them clearly, and review them as the work changes. Do that, and the record starts answering questions before the customer has to repeat themselves, which is what a CRM is for.

If your customer details still live in notes boxes, notebooks, and one long serving team member's memory, [talk to the CodeSol team](https://www.codesoltech.com/contact-us/) about what a field set built for your trade would look like. Bring three questions your team asks customers again and again. Those three questions are usually the first three fields worth building.

*Written by Sharafat Ali, CodeSol Technologies, Austin, TX. Practical guides on automation, CRM, and local business growth.*
