### Analysis records as a JSON document store (MongoDB)

Advantages:

- No database migrations. Reduced complexity/effort, and reduced risk of corrupting old records

Caution:

- Other packages (auth, celery) use standard django ORM. Need to verify that this is compatible with MongoDB
- Need to dockerize the MongoDB server to make this portable

### Iterators

Case 1: We know a list of strings in advance (chr1, chr2, ...), and want a segment of the pipeline to run for each string before merging one output.

Case 2: We do not know the number of elements in the array prior to runtime. (e.g. split fastq into files with 25M reads)

Need to design language in the job specification. This is challenging because iteration can affect steps and files, which are listed separately.

(Complexity in the job description becomes less bad if we have a block diagram editor.)

### File links between sessions

There are several ways files can be declared

1. pre-existing files that will be loaded
2. generated files that will be saved
3. output from one session, input to another
4. none of the above (used only within a session, never checked in.)
5. multiple of the above (e.g. save and transfer to another session)

The Link case, where files are transferred between sessions, is not implemented for proof of concept work. But it will be needed to run analyses with multiple sessions.

### Immutability

For objects that are a universal truth, not a representation of state or of data that does not affect analysis outcomes.

- Creating the same object twice does not create a duplicate.
- Loading an object, editing it, and saving it does not change the object. Rather it creates a new one.
- Loading a relation, editing it, and saving does not change either object. (Creates one new object, or creates a new related object as well?)
- Primary id of an object is a hash of its data content, and there are protections against the two getting out of sync.

### Block diagram editor

Construct workflows through a graphical interface

### Python API for creating a pipeline

Much like https://bitbucket.org/StanfordGBSC/pipsqk

