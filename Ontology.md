@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ns0: <http://webprotege.stanford.edu/> .

<http://webprotege.stanford.edu/project/8cfEDmvf8BGrgjCUcUbbZM> a owl:Ontology .
owl:cardinality
  a owl:AnnotationProperty ;
  rdfs:label "owl:cardinality" .

<http://webprotege.stanford.edu/R86KAm2EwV7nUOuZ3TSqNW4>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "hasBone" ;
  owl:cardinality 2 .

<http://webprotege.stanford.edu/R8D7QscBFbVQBL0fG24ekTk>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isAtTheSameHeightOf" .

<http://webprotege.stanford.edu/R8W8jD2HGYeNANMtA8mBtcC>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isToTheRightOf" .

<http://webprotege.stanford.edu/R90mSt5dZnwSdkWvbQVj6la>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "overlapsWith"^^xsd:string .

<http://webprotege.stanford.edu/R9YHmrMbXBWEdiKjHhXoJXw>
  a owl:ObjectProperty ;
  rdfs:label "hasPart" .

<http://webprotege.stanford.edu/RB7b9wwBsmGhi1HGHMnDblm>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "hasJoint" ;
  owl:cardinality 2 .

<http://webprotege.stanford.edu/RBflFjbLsYzFMy2hL115BId>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isAbove" .

<http://webprotege.stanford.edu/RC5BZLdnlYPRyRpjcoaaxeQ>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isAtTheSameLengthOf" .

<http://webprotege.stanford.edu/RCGc9fDGoKuH5LhnElh8XW>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:domain <http://webprotege.stanford.edu/ReGKxhXs5Z0GEVumYM2AVA> ;
  rdfs:range <http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3> ;
  rdfs:label "hasBody"^^xsd:string .

<http://webprotege.stanford.edu/RCk7azjw9QIFMOepxgufmVx>
  a owl:ObjectProperty ;
  rdfs:label "hasPose" .

<http://webprotege.stanford.edu/RDPDeDRTfbb5nOS7zWrkGHb>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isAtTheSameDepthOf" .

<http://webprotege.stanford.edu/RDeQiSCSw3mDUpctMp7R0lG>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "detectsUser" .

<http://webprotege.stanford.edu/RDicElcoYKPwqPdy1Dwi1gs>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:domain <http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3> ;
  rdfs:range <http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho> ;
  rdfs:label "hasBodyPart" .

<http://webprotege.stanford.edu/RDph9jQfpmSQa57gXKKUs6J>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "hasGestureSegment" .

<http://webprotege.stanford.edu/RNt12jLxjAYDWiFEe0LsMI>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isToTheLeftOf" .

<http://webprotege.stanford.edu/RQfDOlOE3zdK16zgPnY0No>
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label "isBelow" .

<http://webprotege.stanford.edu/R9UYrzxCvYBpNf4BwFbjZD2>
  a owl:DatatypeProperty, owl:FunctionalProperty ;
  rdfs:subPropertyOf owl:topDataProperty ;
  rdfs:domain <http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3> ;
  rdfs:label "hasTrackingId" .

<http://webprotege.stanford.edu/R7broVR9cRDdVlh8QETrf1u>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho>, [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RB7b9wwBsmGhi1HGHMnDblm> ;
    owl:allValuesFrom <http://webprotege.stanford.edu/RDS4musmgMFYL9JwVmpQtR8>
  ] ;
  rdfs:label "Bone" .

<http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho>
  a owl:Class ;
  rdfs:subClassOf owl:Thing ;
  rdfs:label "BodyPart" .

<http://webprotege.stanford.edu/R8slTWVN8XRmdQLPdwah94G>
  a owl:Class ;
  rdfs:subClassOf owl:Thing ;
  rdfs:label "Sensor" .

<http://webprotege.stanford.edu/R983otLOmbKdlvcqklSMB19>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/R9HgQvn6h1VT1PDyQhVEkjo> ;
  owl:disjointWith <http://webprotege.stanford.edu/RN8i1tTAmIaXrDFI5D2gNj> ;
  rdfs:label "Arm" .

<http://webprotege.stanford.edu/R9HgQvn6h1VT1PDyQhVEkjo>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho>, [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/R86KAm2EwV7nUOuZ3TSqNW4> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/R7broVR9cRDdVlh8QETrf1u>
  ] ;
  rdfs:label "Limb" .

<http://webprotege.stanford.edu/R9YjNpKXwfTT4MCfS3dDVs6>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/RC01Yem7PYyXCezkgGDNt2r>, [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RCk7azjw9QIFMOepxgufmVx> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RC7t2a9WDXr8gKDdNirIjPU>
  ] ;
  rdfs:label "GestureSegment" .

<http://webprotege.stanford.edu/RC01Yem7PYyXCezkgGDNt2r>
  a owl:Class ;
  rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RDph9jQfpmSQa57gXKKUs6J> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/R9YjNpKXwfTT4MCfS3dDVs6>
  ] ;
  rdfs:label "Gesture" .

<http://webprotege.stanford.edu/RC7t2a9WDXr8gKDdNirIjPU>
  a owl:Class ;
  rdfs:subClassOf owl:Thing, [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/R9YHmrMbXBWEdiKjHhXoJXw> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ] ;
  rdfs:label "Pose" .

<http://webprotege.stanford.edu/RCvDOxpRdwk4QrFzUduQIgE>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/RC01Yem7PYyXCezkgGDNt2r> ;
  rdfs:label "HandState" .

<http://webprotege.stanford.edu/RDS4musmgMFYL9JwVmpQtR8>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho> ;
  rdfs:label "Joint" .

<http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  a owl:Class ;
  rdfs:subClassOf owl:Thing, [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/R8D7QscBFbVQBL0fG24ekTk> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/R8W8jD2HGYeNANMtA8mBtcC> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/R90mSt5dZnwSdkWvbQVj6la> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RBflFjbLsYzFMy2hL115BId> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RC5BZLdnlYPRyRpjcoaaxeQ> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RDPDeDRTfbb5nOS7zWrkGHb> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RDicElcoYKPwqPdy1Dwi1gs> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RNt12jLxjAYDWiFEe0LsMI> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ], [
    a owl:Restriction ;
    owl:onProperty <http://webprotege.stanford.edu/RQfDOlOE3zdK16zgPnY0No> ;
    owl:someValuesFrom <http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI>
  ] ;
  rdfs:label "Part" .

<http://webprotege.stanford.edu/RN8i1tTAmIaXrDFI5D2gNj>
  a owl:Class ;
  rdfs:subClassOf <http://webprotege.stanford.edu/R9HgQvn6h1VT1PDyQhVEkjo> ;
  rdfs:label "Leg" .

<http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3>
  a owl:Class ;
  rdfs:label "Body" .

<http://webprotege.stanford.edu/ReGKxhXs5Z0GEVumYM2AVA>
  a owl:Class ;
  rdfs:label "User" .

<http://webprotege.stanford.edu/R0SgxEikN3veQxWklldYBD>
  a owl:NamedIndividual, <http://webprotege.stanford.edu/R7broVR9cRDdVlh8QETrf1u> ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBTJrz13ycmXinbOh6ngNwL, ns0:RNlMphAJnjg75K0fTqSQeK ;
  rdfs:label "LeftForearm" .

ns0:R70VUwkfNQudZuLQLTcBkj4
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftShoulder" .

ns0:R723ofTr5LAHtTJKTIOzb1A
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9fnPK71GdwA2OSZNh79gEe, ns0:RzjRNe9LUk8L85YYFjQWmK ;
  rdfs:label "RightUpperarm" .

ns0:R7C9WnBaMSj62q3Dp15ckJ
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9fnPK71GdwA2OSZNh79gEe, ns0:RBr0fXknbJk1haSJ4hygPIK ;
  rdfs:label "RightClavicle" .

ns0:R7UumAC9qXXJebRQO0todjH
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftFoot" .

ns0:R7clnlX7s26pptjtiLeO0td
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftHip" .

ns0:R7hIE7LuUC4PmPrDN2o1gcO
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7hIE7LuUC4PmPrDN2o1gcO, ns0:RkMZ6rExjyHQcbtWYSbcXA ;
  rdfs:label "RightThumb" .

ns0:R7jobzXlEfQBfHeDCDjNVUy
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8pCCCg0jqYCKZxxeWrqGW9, ns0:RoYWDvMPfCCZuYonbq8o5G ;
  rdfs:label "LeftLowerHand" .

ns0:R7yn3zNIjbKOsAr0fZCmGy3
  a owl:NamedIndividual, ns0:R983otLOmbKdlvcqklSMB19 ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R723ofTr5LAHtTJKTIOzb1A, ns0:R7hIE7LuUC4PmPrDN2o1gcO, ns0:R8QF1fVumHBeAhuUay3B0Df, ns0:R92GHwnjmbzcXkjwoFAjowp, ns0:R9gKSRlwuR9FUWEuH8d5559 ;
  rdfs:label "RightArm" .

ns0:R8C0Ybzk41mAIPA0s9JQkfO
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8C0Ybzk41mAIPA0s9JQkfO, ns0:RCmx41tHdNJlL5phbrXZiCs ;
  rdfs:label "Head" .

ns0:R8QF1fVumHBeAhuUay3B0Df
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8UrFEJhDimFcfjyPdoebUC, ns0:RBKQVMdAdWCdn63oa3gzx2b ;
  rdfs:label "RightLowerHand" .

ns0:R8UrFEJhDimFcfjyPdoebUC
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightHand" .

ns0:R8ablwrcaCY8BTQpjSGv4no
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RCUW9DVR6m7CMvqhpsCBkC, ns0:RCcZ0yuA4hYAyIVYHHh1com ;
  rdfs:label "RightThigh" .

ns0:R8kbVllLsYGMOUyywIiBbGE
  a owl:NamedIndividual, ns0:RC7t2a9WDXr8gKDdNirIjPU ;
  ns0:RBflFjbLsYzFMy2hL115BId ns0:RzjRNe9LUk8L85YYFjQWmK ;
  ns0:RDicElcoYKPwqPdy1Dwi1gs ns0:R8UrFEJhDimFcfjyPdoebUC ;
  rdfs:label "RightHandTopOfRightElbow" .

ns0:R8pCCCg0jqYCKZxxeWrqGW9
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftHand" .

ns0:R92GHwnjmbzcXkjwoFAjowp
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  rdfs:label "RightForearm" .

ns0:R9Nhc5XuRFxOgC3fvqCjhN
  a owl:NamedIndividual, ns0:R8slTWVN8XRmdQLPdwah94G ;
  rdfs:label "Kinect" .

ns0:R9Ovq2YyVlXgECpi35j05QJ
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9VI6yjjGzaOMhDAPzJsfmm, ns0:Romia41vf0gHrAZY9omYP2 ;
  rdfs:label "RightFoot"^^xsd:string .

ns0:R9RuveO17UCi6BuCSD6NoU2
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7clnlX7s26pptjtiLeO0td, ns0:RDUDTwbCSJ5zcBWoxyd11NW ;
  rdfs:label "LeftThigh" .

ns0:R9UwqqamoKIJegyrwdX1nTb
  a owl:NamedIndividual, ns0:R983otLOmbKdlvcqklSMB19 ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R0SgxEikN3veQxWklldYBD, ns0:R7jobzXlEfQBfHeDCDjNVUy, ns0:R9ZWO4Z7D1qUy9BSZdTVwx0, ns0:RBNrVPVVMRUf2XH1tpnPzfR, ns0:RBmYCFYFX86OLWHftUSnx6k ;
  rdfs:label "LeftArm" .

ns0:R9VI6yjjGzaOMhDAPzJsfmm
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightAnkle" .

ns0:R9ZWO4Z7D1qUy9BSZdTVwx0
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8pCCCg0jqYCKZxxeWrqGW9, ns0:RBTJrz13ycmXinbOh6ngNwL ;
  rdfs:label "LeftUpperHand" .

ns0:R9fnPK71GdwA2OSZNh79gEe
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightShoulder" .

ns0:R9gKSRlwuR9FUWEuH8d5559
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8UrFEJhDimFcfjyPdoebUC, ns0:RkMZ6rExjyHQcbtWYSbcXA ;
  rdfs:label "RightUpperHand" .

ns0:R9ibVKzPpSPxXwOTpij6QjH
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7UumAC9qXXJebRQO0todjH, ns0:RBSykoq0VLTnAOXgs7v1rWq ;
  rdfs:label "LeftFoot"^^xsd:string .

ns0:R9rfQVpxgQTVFha48wEw2b2
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R70VUwkfNQudZuLQLTcBkj4, ns0:RBr0fXknbJk1haSJ4hygPIK ;
  rdfs:label "LeftClavicle" .

ns0:R9w7LhIXU8KDsqWKWRyx5YS
  a owl:NamedIndividual, ns0:RC01Yem7PYyXCezkgGDNt2r ;
  rdfs:label "WaveRight" .

ns0:RBKQVMdAdWCdn63oa3gzx2b
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightHandTip" .

ns0:RBNrVPVVMRUf2XH1tpnPzfR
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R70VUwkfNQudZuLQLTcBkj4, ns0:RNlMphAJnjg75K0fTqSQeK ;
  rdfs:label "LeftUpperarm" .

ns0:RBSqo6bya16Mf1WdPgNxnb8
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RCUW9DVR6m7CMvqhpsCBkC, ns0:RDOxhsRzKdRCOLmDU4XXZVf ;
  rdfs:label "RightPelvis" .

ns0:RBSykoq0VLTnAOXgs7v1rWq
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftAnkle" .

ns0:RBTJrz13ycmXinbOh6ngNwL
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftWrist" .

ns0:RBeGu5PVuoVh5pOCOYzDJhn
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7clnlX7s26pptjtiLeO0td, ns0:RDOxhsRzKdRCOLmDU4XXZVf ;
  rdfs:label "LeftPelvis" .

ns0:RBmYCFYFX86OLWHftUSnx6k
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBTJrz13ycmXinbOh6ngNwL, ns0:RBmYCFYFX86OLWHftUSnx6k ;
  rdfs:label "LeftThumb" .

ns0:RBr0fXknbJk1haSJ4hygPIK
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "SpineShoulder" .

ns0:RC32BfV0N6xkCby2gT5raIf
  a owl:NamedIndividual, ns0:RN8i1tTAmIaXrDFI5D2gNj ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R9RuveO17UCi6BuCSD6NoU2, ns0:R9ibVKzPpSPxXwOTpij6QjH, ns0:RC3Ai5za8Xf5h6AbeKJzdrh ;
  rdfs:label "LeftLeg" .

ns0:RC3Ai5za8Xf5h6AbeKJzdrh
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBSykoq0VLTnAOXgs7v1rWq, ns0:RDUDTwbCSJ5zcBWoxyd11NW ;
  rdfs:label "LeftShin" .

ns0:RCUW9DVR6m7CMvqhpsCBkC
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightHip" .

ns0:RCY85dKTRJARQrRJmd2LKP3
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "SpineMid" .

ns0:RCbAGRa1hdhc84Lp0je6NLY
  a owl:NamedIndividual, ns0:R8iUo8vGybVri2lwkJzE1Ho ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R7clnlX7s26pptjtiLeO0td, ns0:RCUW9DVR6m7CMvqhpsCBkC, ns0:RDccdNAuuw4RvFZvx5Sh91U, ns0:RNwmMjQ11rgWGQdQ8GLef7 ;
  rdfs:label "Torso" .

ns0:RCcZ0yuA4hYAyIVYHHh1com
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightKnee" .

ns0:RCmx41tHdNJlL5phbrXZiCs
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBr0fXknbJk1haSJ4hygPIK, ns0:RCmx41tHdNJlL5phbrXZiCs ;
  rdfs:label "Neck" .

ns0:RCxFHPMmUE2MjQNw1Ze3jWY
  a owl:NamedIndividual, ns0:R9YjNpKXwfTT4MCfS3dDVs6 ;
  rdfs:label "RightHandTopLeftOfRightElbow" .

ns0:RD1gfTmf6FXgXq82OoiLkAR
  a owl:NamedIndividual, ns0:RN8i1tTAmIaXrDFI5D2gNj ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R8ablwrcaCY8BTQpjSGv4no, ns0:R9Ovq2YyVlXgECpi35j05QJ, ns0:RfAnN4XaUa4962LwH9uqOt ;
  rdfs:label "RightLeg" .

ns0:RDG1WZa81eNMwIH3T5KvdPi
  a owl:NamedIndividual, ns0:R8iUo8vGybVri2lwkJzE1Ho ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R8C0Ybzk41mAIPA0s9JQkfO, ns0:RCmx41tHdNJlL5phbrXZiCs ;
  rdfs:label "Top" .

ns0:RDOxhsRzKdRCOLmDU4XXZVf
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "HipCenter" .

ns0:RDUDTwbCSJ5zcBWoxyd11NW
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftKnee" .

ns0:RDccdNAuuw4RvFZvx5Sh91U
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBr0fXknbJk1haSJ4hygPIK, ns0:RCY85dKTRJARQrRJmd2LKP3 ;
  rdfs:label "UpperBack" .

ns0:RNlMphAJnjg75K0fTqSQeK
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftElbow" .

ns0:RNwmMjQ11rgWGQdQ8GLef7
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RCY85dKTRJARQrRJmd2LKP3, ns0:RDOxhsRzKdRCOLmDU4XXZVf ;
  rdfs:label "LowerBack" .

ns0:RfAnN4XaUa4962LwH9uqOt
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9VI6yjjGzaOMhDAPzJsfmm, ns0:RCcZ0yuA4hYAyIVYHHh1com ;
  rdfs:label "RightShin" .

ns0:RkMZ6rExjyHQcbtWYSbcXA
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightWrist" .

ns0:Ro9qKTC8Jyi90nSO6YJ1s7
  a owl:NamedIndividual, ns0:R9YjNpKXwfTT4MCfS3dDVs6 ;
  rdfs:label "RightHandTopRightOfRightElbow" .

ns0:RoYWDvMPfCCZuYonbq8o5G
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "LeftHandTip" .

ns0:Romia41vf0gHrAZY9omYP2
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightFoot" .

ns0:RzjRNe9LUk8L85YYFjQWmK
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label "RightElbow" .