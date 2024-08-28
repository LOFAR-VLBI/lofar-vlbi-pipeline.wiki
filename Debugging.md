This page is a collection of errors (and, if solved, their resolution).

Error:

ERROR Unhandled error, try again with --debug for more information:
  'CommentedSeq' object has no attribute 'startswith'

Cause:

This is a JSON or YAM formatting issue. Ensure that the variable file is properly formatted. ...

Error:

test.json:2:5: the `<variable>` field is not valid because
                 is not a dict

Cause:

The input variable points to a JSON or YAML dictionary. If this dictionary is dict.json with e.g. directories, make sure that it is defined in the CWL as

- id: dict
  type: Directory[]

I.e. make sure that the [] operator is specified. See https://www.commonwl.org/v1.0/CommandLineTool.html#Document_preprocessing.