# Week 3 — Build a GUI that edits records

In [Week 2](Week_2_GUI_Student_Guide.md), the ticket calculator read the current form, checked the quantity and displayed a total. This week, the form belongs to an equipment-loan register. The equipment coordinator can find a loan, correct its details and return to the list. A click on **Apply changes** now has a lasting effect on the records held by the running program.

Start with a common situation. Mai and Ava both borrowed a Camera. When the coordinator selects one of those loans to edit, the program needs to find the right record even if the order of the rows changes. We will follow one loan from the list into the form, through validation, and back to the list. Then we will follow the same data into a file and open it again.

## 1. Read the list and the edit form

Imagine that Noah has already borrowed two microphones. The coordinator needs to change his quantity to three. They first find his row in the **loan list**. When they click **Edit selected**, the **loan details** form opens with his current values filled in. The heading **Editing L102** shows which loan they are working on throughout the edit.

```text
Loan list                           Loan details
---------------------------------   ---------------------------------
ID     Item    Borrower  Quantity   Editing L102
L101   Camera  Mai       1           Item           [Mic          v]
L102   Mic     Noah      2           Borrower       [Noah           ]
L103   Camera  Ava       1           Quantity (1–5) [2              ]
                                     [ ] Returned
[New loan] [Edit selected]           [Apply changes] [Back]
[Open file] [Save file]              Feedback appears here
```

The mock-up puts the views side by side so you can compare them. In the application they share one window and appear one at a time. The list is designed for scanning across several loans. The form is designed for inspecting and changing one loan. For example, **Returned** appears in the form even though it has no column in the summary table. You can check its value by opening the record.

| Information or task | Design choice | How it helps the coordinator |
|---|---|---|
| Find Noah's loan among other loans | A table with ID, item, borrower and quantity columns | The coordinator can scan a column for the value they know, then read across its row. |
| Identify the loan while editing | A heading such as **Editing L102** | The coordinator can check the target after the list has been hidden. |
| Choose an item from the equipment catalogue | A selection-only dropdown containing Camera, Mic and Tripod | Everyone chooses from the same item names, so the list uses consistent labels. |
| Enter a borrower and quantity | Text fields labelled **Borrower** and **Quantity (1–5)** | The labels remain visible while typing. The quantity label tells the coordinator the range before submission. |
| Mark the equipment as returned | A checkbox | One click switches the independent Returned value between true and false. |
| Correct invalid input | Written feedback near the form | The coordinator can see the rule and the entered value together while making a correction. |

Run the [worked example](#run-the-worked-example). On the list, find L102 and predict the values that will appear in the form. Open it and check your prediction. Click **Back** without making an edit and check which row is selected when you return. Try activating **Edit selected** before choosing a row on a fresh launch. The button becomes available when the coordinator has a target.

## 2. Use the selected ID to find the record

A **record** groups the values that belong to one loan. Each named value is a **field**. The record for L102 includes the item Mic, the borrower Noah, quantity 2 and a Returned value of false. In memory, the application holds these loan records in a dictionary. A loan ID is the key that lets the program retrieve its record.

The table is a view built from those records. Each visible row displays selected fields. The program still has access to the full record when the coordinator opens the form. This is how the form can show Returned even though the table only shows ID, item, borrower and quantity.

### Follow a row when its position changes

**Unique** means that each ID refers to one loan in the register. **Stable** means that the loan keeps that ID when its details or display position change. An item name cannot serve this purpose because both L101 and L103 are Camera loans. A display position also changes when the list is reordered.

![L102 moves from the second row to the first row while its ID and loan details stay the same.](gui_02_svg/08-stable-identity.svg)

Suppose L102 starts in the second row and now appears first. Noah's borrower name and quantity still belong to L102. The Edit callback should read **L102** from the selected row, find the record with that key, and fill the form from that record. If it used the row's position to look up a separate list that was still in its original order, it could open a different loan.

In the Python example, the table is a Tkinter **Treeview**. Each row has an internal identifier called an `iid`. When the program builds the table, it uses the loan ID as the row's `iid` and also shows that ID in the first column. The first column helps the user recognise the record. The internal identifier lets the program retrieve it. Because the table uses single selection, Edit expects one selected ID or an empty selection. It checks for a selection before reading an ID.

**Try it on paper.** Write the rows in this order, L103, L102, L101. If the coordinator selects the first row, write down the row position, loan ID and borrower separately. Then move L103 to the bottom and answer the same question for that loan. Explain which of the three values the program should use as its lookup key.

## 3. Validate a draft before changing the record

Open L102. The quantity field starts at **2** because that is the value in the record. Type **9**. The form now shows 9, and the record in memory still contains 2. The **draft** is the set of values currently in the form, waiting for the coordinator to apply them.

![The form rejects draft quantity 9 and keeps the record at 2. After correction, Apply updates L102 to 3.](gui_02_svg/09-draft-and-apply.svg)

### Follow the Apply button through both outcomes

1. **Read the draft and its target.** The callback reads the current controls. It already knows the target is L102 because it captured the selected ID when the form opened.
2. **Check the whole draft.** Quantity arrives from the text field as text. The value `9` can be converted to an integer, so it passes the type check. It fails the range check because the register accepts 1 to 5.
3. **Respond to the result.** When a check fails, the form shows a specific message and stays open. The coordinator can correct the entered value. Once every check passes, the program updates the record for L102, refreshes the list and selects L102 again.

Run that sequence. After 9 is rejected, leave it in the form long enough to read the message. Change it to **3** and click **Apply changes** again. Now the list shows 3 on the L102 row. The other two loans still have quantity 1, and there are still three records. This confirms that the action edited one existing record.

### Match the feedback to the check that failed

| Field or example | What the program checks | Effect on the form |
|---|---|---|
| An empty borrower name or one made of spaces | **Existence.** After trimming surrounding spaces, there must be some text. | The message asks for the borrower's name. |
| A blank quantity | **Existence.** There must be a value before conversion. | The message asks for a quantity. |
| Quantity entered as `two` or `3.5` | **Type.** The field must convert to an integer. | The message asks for a whole number. |
| Quantity entered as `9` | **Range.** The converted number must be between 1 and 5 inclusive. | The message gives the permitted range. |
| An item selection | The item must belong to the catalogue. A dropdown helps the user select a listed item, and the program checks the value before accepting the record. | The message gives the available choices if the value is missing or invalid. |

These checks answer whether the values meet the register's rules. A borrower name with text passes the existence check. The coordinator would need to compare it with an authoritative source, such as a signed loan slip, to check that it names the correct person.

### Decide what Back should do

If you open L102 and immediately click **Back**, the form has no changes to discard, so it can return directly to the list. If you type a different borrower and then click Back, you have a changed draft. The confirmation gives you the chance to keep editing or discard your changes.

To tell those situations apart, the program takes a copy of the original form values when it opens the record. It compares the current draft with that copy when Back is clicked. This works even if you type a different name and then restore the original. When you return to the list, the selection identifies the active loan and keyboard focus returns to the table so you can continue navigating with the keyboard.

## 4. Test the edit and work back from a symptom

A test starts with a known state, an action and an expected result. For this register, the result includes both what the form does and which loan the list shows afterwards. Write the **expected result** from the requirements before you run the test. Record the **actual result** from what you observe. If the outcomes differ, keep the actual result in your notes so the problem can be reproduced.

The fourth row groups possible test inputs. In your own test table, give each input its own row so you can tell which check passed or failed. Start from the sample loans when a test needs L102 to have quantity 2.

| Starting point and action | Expected result | Actual result |
|---|---|---|
| L102 starts at 2. Enter `9` and click Apply. Then use Back and confirm discard. | Apply shows the range message and leaves 9 in the form. After discard, the list selects L102 and still shows 2. | |
| L102 starts at 2. Open it, enter `3` and click Apply. | L102 shows 3 and is selected. L101 and L103 still show 1. There are three loans. | |
| Open L102, change the borrower, then click Back and choose to keep editing. | The form stays open with the entered borrower. When you later discard the edit, L102 still belongs to Noah. | |
| Try `1`, `5`, `0`, `6`, `two` and a blank quantity in separate trials. | The valid lower and upper boundaries are 1 and 5. Just outside them, 0 and 6 are rejected. `two` fails the type check and a blank fails the existence check. | |

### Diagnose an edit to the wrong loan

Imagine a faulty version of the program. You select L102, enter 3 and click Apply, but the list shows that **L101** now has quantity 3. This is a **logic error**. A valid value reached the wrong record. Start by finding where the ID changed. A breakpoint pauses the program so you can inspect a value, and a temporary print statement can record it while the callback runs.

| Point to inspect | Expected in this test | What a difference would tell you |
|---|---|---|
| Edit reads the selected row. | The selected ID is L102. | Check how the table connects a visible row to its internal ID. |
| The form opens. | The edit target is L102 and the borrower is Noah. | Check the lookup and which ID was kept as the edit target. |
| Apply writes the accepted record. | The update uses ID L102 and quantity 3. | If the two earlier IDs were correct, check the key passed to the record update. |
| The list is refreshed. | L102 displays 3 and L101 displays 1. | If the stored values are correct, check which records supply the displayed rows. |

After making a correction, rerun the same sequence first. Then edit a different loan and repeat a rejected edit. That gives evidence that the fix works for the original failure and that related behaviour still works.

## 5. Add a loan and follow the data into a file

Once the edit works, reuse the detail form to create a loan. **New loan** opens an empty draft and starts the Returned checkbox unchecked. **Add loan** checks the same rules as Apply. When the draft passes validation, the program allocates an unused ID and inserts one new record. The sample register already has L101, L102 and L103, so the first new loan is L104. The program checks available IDs against its current records, including any loans it has opened from a file.

An edit updates an existing ID and keeps the record count the same. An add creates a new ID and increases the count by one. The change to the count is a useful part of both test results.

### Know what Apply and Save each update

![Apply changes updates records in memory. Save copies those records to disk. Open loads checked records into memory.](gui_02_svg/10-working-and-saved-data.svg)

Imagine a file already contains L102 with quantity 2. You open it and edit the loan to quantity 3. Follow the value through these actions.

| Action | Draft and list | Saved file |
|---|---|---|
| Type 3 in the edit form. | The draft shows 3. The record in memory still contains 2. | Still contains 2. |
| Click **Apply changes**. | The record and table now show 3. The application says there are unsaved changes. | Still contains 2. |
| Successfully **Save file** to the same file. | The record and table still show 3. The application confirms the save. | Now contains 3. |
| Restart the program and **Open file**. | After Open succeeds, the restored list shows 3. | Still contains 3. |

The file is CSV because each loan has the same set of fields. The header names the columns and each following row stores one loan. The writer saves the records held in memory. When the reader opens a file, it interprets the text in the quantity column as an integer and the text in Returned as a Boolean. The record then behaves like one created through the form.

### Check an opened file before replacing the list

A file can contain a valid first row and an invalid later row. If the application replaced the data as it read each line, a later error could leave an incomplete list on screen. The reader builds a separate collection first. It checks the header, each row's values and the uniqueness of every ID. Only a file that passes all those checks can replace the records in memory.

Cancelling the file picker keeps the current list. An invalid file produces a message and leaves the previous records visible so the coordinator can choose again. When a valid file is ready to replace unsaved work, the program asks the coordinator whether to discard those changes. This makes the decision visible at the point where the data would change.

**Try a save and reload.**

1. Start with the three sample loans. Add a Tripod loan for Linh with quantity 2 and check that L104 appears once.
2. Edit L102 to quantity 3. Save the four records as a new CSV file.
3. Restart and open that file. Check the four IDs, L102's quantity of 3, and L104's item and borrower.
4. Make a separate copy of the CSV. In that copy, change L104's ID to L102, leaving the original L102 row in place. Try to open the copy. Check that an error is shown and that the four valid loans remain on screen.

## 6. Transfer the workflow to workshop bookings

A school coordinator wants a register for two workshops, **Robotics** and **Digital Art**. The list currently has the bookings below. Each booking needs a stable ID, a student name, a workshop and a whole number of places from 1 to 5 inclusive.

| Booking ID | Student | Workshop | Places |
|---|---|---|---|
| B201 | Linh | Robotics | 3 |
| B202 | Ava | Digital Art | 1 |

1. **Design the two views.** Sketch the list and the form that opens for B201. Mark where the ID appears, how the coordinator chooses a workshop and where they see an error if they enter 0 places.
2. **Specify what Apply does.** Describe how the application finds B201 and which rules it checks. Show what should happen when the draft contains 0, then when the coordinator corrects it to 4. Include the effect on B202.
3. **Test the design.** Write expected results for both edits. If you adapt the Python example, run your tests and record actual results. In either case, explain how the coordinator could still open B201 after B202 moves above it.
4. **Justify one choice.** Pick one feature visible in your mock-up and explain how it helps the coordinator. For example, a selection-only Workshop dropdown presents the two permitted names at the point of entry, making it easier to choose a valid value.

### Connect the work to VCE assessments

For **Unit 3 Outcome 1**, use the equipment-loan mock-up as a supplied design. It gives you behaviour to implement and test, including what happens after a valid edit and what the user sees after rejection. For **Unit 3 Outcome 2**, use the workshop sketch to practise explaining a design decision. State the feature and link it to what the user needs to do on that screen. [VCAA Applied Computing Study Design](https://vcaacorporateprod.prod.acquia-sites.com/sites/default/files/2026-06/2025AppliedComputingStudyDesign.docx)

For written practice, **2025 Section C Question 8** asks you to justify a user experience characteristic from each of two interface sketches. Use a visible detail from the relevant sketch and explain its effect. **Question 11** uses pseudocode and a testing table. First identify the validation technique, then derive the expected result for each case from the given inputs and rules. [Question 8](https://vcaacorporateprod.prod.acquia-sites.com/sites/default/files/2025-12/2025-AppliedComp-SoftwareDev.pdf#page=24) · [Question 11](https://vcaacorporateprod.prod.acquia-sites.com/sites/default/files/2025-12/2025-AppliedComp-SoftwareDev.pdf#page=28)

## Run the worked example

Download [equipment_loan_gui.py](equipment_loan_gui.py) and run `python equipment_loan_gui.py` on a computer with Tkinter. If needed, run `python -m tkinter` to check your installation.

Run the edit once before opening the source. When you are ready to trace the code, start with `edit_selected`, then read `apply_changes` and `validate_loan` in that order. Come back to the reader and writer when you reach the file exercise.

### Optional bridge from the ticket calculator

The [extended ticket calculator](ticket_choices_gui.py) gives another example of deciding which event should change which value. The **Standard** and **Member** radio buttons represent one shared choice. The **Session** dropdown offers Morning or Afternoon. Both selections are read when Calculate produces a quote.

Calculate a quote for two standard tickets. Then choose Member without recalculating. The quote clears because it described the earlier selection. Calculate again to get the member total, then try **Clear** to restore the form's starting values. Compare the two applications. The calculator clears an out-of-date result as soon as an input changes. The register retains the accepted record while the user edits a draft, and updates that record after Apply succeeds.
