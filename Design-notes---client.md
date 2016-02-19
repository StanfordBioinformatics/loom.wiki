# Upload files

Upload a single file

    loom upload file x.txt

Upload and rename a single file

    loom upload file x.txt --rename y.txt

Upload and rename a list of files

    loom upload file x.txt y.txt -- rename a.txt b.txt

Upload and rename a list of files and create an array

    loom upload file x.txt y.txt --rename a.txt b.txt

Run a pipeline and assign files

    loom run workflowx input1=x.txt input2=y.txt

Run a pipeline and assign strings, booleans, or integers

    loom run workflowx input1=3 input2=false input3=chr1

Run a pipeline and assign strings, boolean, or integer arrays

    loom run workflowx input1=3,4,5 input3=false,true,false input4=chr1,chr2,chr3

Run a pipeline and pass the inputs as a JSON

    loom run workflowx --inputs inputs.json
    {"input1": [3,4,5], "input3": [false,true,false], "input4": ["chr1","chr2","chr3"]}
