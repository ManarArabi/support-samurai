# Worked example

A fictional thread in a fictional public-library app:

> **Lina (QA):** On staging, member `qa.member2` sees a reading list called "Summer thrillers" on her My Lists page. She never made it: list `list_7041`. Bug?

Support Samurai reacts 👀, reads the story, traces the My Lists query **and** the importer that wrote the list, and looks the list up in staging. Then it saves this draft in the thread:

> **Yes, this is a bug on our side.**
>
> - Reading list `list_7041` was added through the bulk import, and lists added that way have no owner.
> - My Lists shows lists with no owner to every member, which is why `qa.member2` sees it.
>
> Please open a bug with this list id and the story line; the team will handle it.
>
> ```json
> { "id": "list_7041", "name": "Summer thrillers", "ownerId": null, "source": "csv_import" }
> ```
>
> ---
> **LIB-212:** "Reading lists are private: a member sees only the lists they own."
>
> ---
> *Notes for you, delete before sending*
> - **Asked:** why a list she didn't create shows on her My Lists page.
> - **What happens:** lists without an owner are shown to every member.
> - **Why:** CSV importer leaves `ownerId` empty (confirmed, code) -> the list has `ownerId: null` on staging (confirmed, data) -> the My Lists query includes `ownerId: null` (confirmed, code).
> - **Reply says:** bug, cause, ask QA to open it.
> - **Open question:** should imported lists belong to the member who imported them? (product)
> - **Ticket:** LIB-212, "Reading lists are private: a member sees only the lists they own."
> - **Checklist:** ✅ all 14 items

You read it, delete the notes, and press send.
