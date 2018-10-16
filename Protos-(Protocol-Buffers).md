The project uses `protocol buffers <https://developers.google.com/protocol-buffers/>`_ to carry out messaging between backend components. In order to leverage them in the code, they must be compiled first from protos/[schema].proto to [target]/protobuf/[schema]_pb2.py

Protobuf folders were committed to the repository to eliminate pathing issues in the IDE, and to avoid confusion around their absence upon project checkout. 

The protos/ directory and the ./bin/protogen file are still located in the repository despite the protobuf folders being committed. This is to support future compilation when message schemas change.  The protogen script is what generates the files for the folder protos to the correct locations.

When would I need to autogenerate?
----------------------------------
1. When you make changes to a proto message schema (ie adding a new field to the message).
2. When calling ./bin/build -p it is an explicit call for autogeneration.

*note* In order to run protogen directly, you will need to have associated pip dependencies installed:
`python -m pip install grpcio-tools googleapis-common-protos`


