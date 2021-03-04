# md-proposal

## Mark CD comments
### Models
- The models used in these serializations do not map to any existing model/model-in-progress with the possible exception of Dataset.  
  This makes it difficult to compare annotations since the basis is not the same.

### Annotation
- Annotation syntax allows for duplicating content, or referencing PARAM|FIELD if ID is available
    - so, I think this syntax has minimal impact on the native content.
    - FIELDs, I suppose, MUST have an ID.  This is true with all of the annotation schemes?
- Relies on clients to use VOTable content to fully resolve model elements.
    - use FIELD ucd="phot.flux" or "phot.mag" to identify/destinguish the nature of the axis as Magnitude vs Flux  
      The UCD value is the ONLY difference.  Well, the PhotCal instance includes a reference to the respective columns, but that is not part of the PhotDM model.
- Allows for annotating multiple versions of any particular object
    - meas:Position may have different content in Measurement V1.0, V1.3 and V2.0.  This scheme allows annotating multiple versions, with the expectations that users will find the one that they understand/prefer.  
        - VODML modeling requires Model A imports a specific version of Model B.  So a ds:Target.position expects a specific version of meas:Position.
        - this does not necessarily mean that the annotation must be so directly connected.  In the other extreme, COOSYS and TIMESYS can be considered annotations of many versions of coords:SpaceSys and coords:TimeSys, but the mapping is less clear.
        - I don't have a suggested solution here, but I don't think the answer is to disassociate the models, so that it is not possible to specify that ds:Target.position MUST be a meas:Position instance rather than photDM:PhotCal or duplicating meas:Position within Dataset.


***
