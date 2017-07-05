  <pre id="result" class="prettyprint"><code>@prefix owl: &lt;http://www.w3.org/2002/07/owl#&gt; .
@prefix rdfs: &lt;http://www.w3.org/2000/01/rdf-schema#&gt; .
@prefix xsd: &lt;http://www.w3.org/2001/XMLSchema#&gt; .
@prefix ns0: &lt;http://webprotege.stanford.edu/&gt; .

&lt;http://webprotege.stanford.edu/project/8cfEDmvf8BGrgjCUcUbbZM&gt; a owl:Ontology .
owl:cardinality
  a owl:AnnotationProperty ;
  rdfs:label &quot;owl:cardinality&quot; .

&lt;http://webprotege.stanford.edu/R86KAm2EwV7nUOuZ3TSqNW4&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;hasBone&quot; ;
  owl:cardinality 2 .

&lt;http://webprotege.stanford.edu/R8D7QscBFbVQBL0fG24ekTk&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isAtTheSameHeightOf&quot; .

&lt;http://webprotege.stanford.edu/R8W8jD2HGYeNANMtA8mBtcC&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isToTheRightOf&quot; .

&lt;http://webprotege.stanford.edu/R90mSt5dZnwSdkWvbQVj6la&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;overlapsWith&quot;^^xsd:string .

&lt;http://webprotege.stanford.edu/R9YHmrMbXBWEdiKjHhXoJXw&gt;
  a owl:ObjectProperty ;
  rdfs:label &quot;hasPart&quot; .

&lt;http://webprotege.stanford.edu/RB7b9wwBsmGhi1HGHMnDblm&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;hasJoint&quot; ;
  owl:cardinality 2 .

&lt;http://webprotege.stanford.edu/RBflFjbLsYzFMy2hL115BId&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isAbove&quot; .

&lt;http://webprotege.stanford.edu/RC5BZLdnlYPRyRpjcoaaxeQ&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isAtTheSameLengthOf&quot; .

&lt;http://webprotege.stanford.edu/RCGc9fDGoKuH5LhnElh8XW&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:domain &lt;http://webprotege.stanford.edu/ReGKxhXs5Z0GEVumYM2AVA&gt; ;
  rdfs:range &lt;http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3&gt; ;
  rdfs:label &quot;hasBody&quot;^^xsd:string .

&lt;http://webprotege.stanford.edu/RCk7azjw9QIFMOepxgufmVx&gt;
  a owl:ObjectProperty ;
  rdfs:label &quot;hasPose&quot; .

&lt;http://webprotege.stanford.edu/RDPDeDRTfbb5nOS7zWrkGHb&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isAtTheSameDepthOf&quot; .

&lt;http://webprotege.stanford.edu/RDeQiSCSw3mDUpctMp7R0lG&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;detectsUser&quot; .

&lt;http://webprotege.stanford.edu/RDicElcoYKPwqPdy1Dwi1gs&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:domain &lt;http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3&gt; ;
  rdfs:range &lt;http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho&gt; ;
  rdfs:label &quot;hasBodyPart&quot; .

&lt;http://webprotege.stanford.edu/RDph9jQfpmSQa57gXKKUs6J&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;hasGestureSegment&quot; .

&lt;http://webprotege.stanford.edu/RNt12jLxjAYDWiFEe0LsMI&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isToTheLeftOf&quot; .

&lt;http://webprotege.stanford.edu/RQfDOlOE3zdK16zgPnY0No&gt;
  a owl:ObjectProperty ;
  rdfs:subPropertyOf owl:topObjectProperty ;
  rdfs:label &quot;isBelow&quot; .

&lt;http://webprotege.stanford.edu/R9UYrzxCvYBpNf4BwFbjZD2&gt;
  a owl:DatatypeProperty, owl:FunctionalProperty ;
  rdfs:subPropertyOf owl:topDataProperty ;
  rdfs:domain &lt;http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3&gt; ;
  rdfs:label &quot;hasTrackingId&quot; .

&lt;http://webprotege.stanford.edu/R7broVR9cRDdVlh8QETrf1u&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho&gt;, [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RB7b9wwBsmGhi1HGHMnDblm&gt; ;
    owl:allValuesFrom &lt;http://webprotege.stanford.edu/RDS4musmgMFYL9JwVmpQtR8&gt;
  ] ;
  rdfs:label &quot;Bone&quot; .

&lt;http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho&gt;
  a owl:Class ;
  rdfs:subClassOf owl:Thing ;
  rdfs:label &quot;BodyPart&quot; .

&lt;http://webprotege.stanford.edu/R8slTWVN8XRmdQLPdwah94G&gt;
  a owl:Class ;
  rdfs:subClassOf owl:Thing ;
  rdfs:label &quot;Sensor&quot; .

&lt;http://webprotege.stanford.edu/R983otLOmbKdlvcqklSMB19&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/R9HgQvn6h1VT1PDyQhVEkjo&gt; ;
  owl:disjointWith &lt;http://webprotege.stanford.edu/RN8i1tTAmIaXrDFI5D2gNj&gt; ;
  rdfs:label &quot;Arm&quot; .

&lt;http://webprotege.stanford.edu/R9HgQvn6h1VT1PDyQhVEkjo&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho&gt;, [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/R86KAm2EwV7nUOuZ3TSqNW4&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/R7broVR9cRDdVlh8QETrf1u&gt;
  ] ;
  rdfs:label &quot;Limb&quot; .

&lt;http://webprotege.stanford.edu/R9YjNpKXwfTT4MCfS3dDVs6&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/RC01Yem7PYyXCezkgGDNt2r&gt;, [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RCk7azjw9QIFMOepxgufmVx&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RC7t2a9WDXr8gKDdNirIjPU&gt;
  ] ;
  rdfs:label &quot;GestureSegment&quot; .

&lt;http://webprotege.stanford.edu/RC01Yem7PYyXCezkgGDNt2r&gt;
  a owl:Class ;
  rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RDph9jQfpmSQa57gXKKUs6J&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/R9YjNpKXwfTT4MCfS3dDVs6&gt;
  ] ;
  rdfs:label &quot;Gesture&quot; .

&lt;http://webprotege.stanford.edu/RC7t2a9WDXr8gKDdNirIjPU&gt;
  a owl:Class ;
  rdfs:subClassOf owl:Thing, [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/R9YHmrMbXBWEdiKjHhXoJXw&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ] ;
  rdfs:label &quot;Pose&quot; .

&lt;http://webprotege.stanford.edu/RCvDOxpRdwk4QrFzUduQIgE&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/RC01Yem7PYyXCezkgGDNt2r&gt; ;
  rdfs:label &quot;HandState&quot; .

&lt;http://webprotege.stanford.edu/RDS4musmgMFYL9JwVmpQtR8&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho&gt; ;
  rdfs:label &quot;Joint&quot; .

&lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  a owl:Class ;
  rdfs:subClassOf owl:Thing, [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/R8D7QscBFbVQBL0fG24ekTk&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/R8W8jD2HGYeNANMtA8mBtcC&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/R90mSt5dZnwSdkWvbQVj6la&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RBflFjbLsYzFMy2hL115BId&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RC5BZLdnlYPRyRpjcoaaxeQ&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RDPDeDRTfbb5nOS7zWrkGHb&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RDicElcoYKPwqPdy1Dwi1gs&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/R8iUo8vGybVri2lwkJzE1Ho&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RNt12jLxjAYDWiFEe0LsMI&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ], [
    a owl:Restriction ;
    owl:onProperty &lt;http://webprotege.stanford.edu/RQfDOlOE3zdK16zgPnY0No&gt; ;
    owl:someValuesFrom &lt;http://webprotege.stanford.edu/RDjs6o87a1uorsJNyNkFboI&gt;
  ] ;
  rdfs:label &quot;Part&quot; .

&lt;http://webprotege.stanford.edu/RN8i1tTAmIaXrDFI5D2gNj&gt;
  a owl:Class ;
  rdfs:subClassOf &lt;http://webprotege.stanford.edu/R9HgQvn6h1VT1PDyQhVEkjo&gt; ;
  rdfs:label &quot;Leg&quot; .

&lt;http://webprotege.stanford.edu/RRT7jqwhKrsEbWqdJoMHB3&gt;
  a owl:Class ;
  rdfs:label &quot;Body&quot; .

&lt;http://webprotege.stanford.edu/ReGKxhXs5Z0GEVumYM2AVA&gt;
  a owl:Class ;
  rdfs:label &quot;User&quot; .

&lt;http://webprotege.stanford.edu/R0SgxEikN3veQxWklldYBD&gt;
  a owl:NamedIndividual, &lt;http://webprotege.stanford.edu/R7broVR9cRDdVlh8QETrf1u&gt; ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBTJrz13ycmXinbOh6ngNwL, ns0:RNlMphAJnjg75K0fTqSQeK ;
  rdfs:label &quot;LeftForearm&quot; .

ns0:R70VUwkfNQudZuLQLTcBkj4
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftShoulder&quot; .

ns0:R723ofTr5LAHtTJKTIOzb1A
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9fnPK71GdwA2OSZNh79gEe, ns0:RzjRNe9LUk8L85YYFjQWmK ;
  rdfs:label &quot;RightUpperarm&quot; .

ns0:R7C9WnBaMSj62q3Dp15ckJ
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9fnPK71GdwA2OSZNh79gEe, ns0:RBr0fXknbJk1haSJ4hygPIK ;
  rdfs:label &quot;RightClavicle&quot; .

ns0:R7UumAC9qXXJebRQO0todjH
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftFoot&quot; .

ns0:R7clnlX7s26pptjtiLeO0td
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftHip&quot; .

ns0:R7hIE7LuUC4PmPrDN2o1gcO
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7hIE7LuUC4PmPrDN2o1gcO, ns0:RkMZ6rExjyHQcbtWYSbcXA ;
  rdfs:label &quot;RightThumb&quot; .

ns0:R7jobzXlEfQBfHeDCDjNVUy
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8pCCCg0jqYCKZxxeWrqGW9, ns0:RoYWDvMPfCCZuYonbq8o5G ;
  rdfs:label &quot;LeftLowerHand&quot; .

ns0:R7yn3zNIjbKOsAr0fZCmGy3
  a owl:NamedIndividual, ns0:R983otLOmbKdlvcqklSMB19 ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R723ofTr5LAHtTJKTIOzb1A, ns0:R7hIE7LuUC4PmPrDN2o1gcO, ns0:R8QF1fVumHBeAhuUay3B0Df, ns0:R92GHwnjmbzcXkjwoFAjowp, ns0:R9gKSRlwuR9FUWEuH8d5559 ;
  rdfs:label &quot;RightArm&quot; .

ns0:R8C0Ybzk41mAIPA0s9JQkfO
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8C0Ybzk41mAIPA0s9JQkfO, ns0:RCmx41tHdNJlL5phbrXZiCs ;
  rdfs:label &quot;Head&quot; .

ns0:R8QF1fVumHBeAhuUay3B0Df
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8UrFEJhDimFcfjyPdoebUC, ns0:RBKQVMdAdWCdn63oa3gzx2b ;
  rdfs:label &quot;RightLowerHand&quot; .

ns0:R8UrFEJhDimFcfjyPdoebUC
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightHand&quot; .

ns0:R8ablwrcaCY8BTQpjSGv4no
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RCUW9DVR6m7CMvqhpsCBkC, ns0:RCcZ0yuA4hYAyIVYHHh1com ;
  rdfs:label &quot;RightThigh&quot; .

ns0:R8kbVllLsYGMOUyywIiBbGE
  a owl:NamedIndividual, ns0:RC7t2a9WDXr8gKDdNirIjPU ;
  ns0:RBflFjbLsYzFMy2hL115BId ns0:RzjRNe9LUk8L85YYFjQWmK ;
  ns0:RDicElcoYKPwqPdy1Dwi1gs ns0:R8UrFEJhDimFcfjyPdoebUC ;
  rdfs:label &quot;RightHandTopOfRightElbow&quot; .

ns0:R8pCCCg0jqYCKZxxeWrqGW9
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftHand&quot; .

ns0:R92GHwnjmbzcXkjwoFAjowp
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  rdfs:label &quot;RightForearm&quot; .

ns0:R9Nhc5XuRFxOgC3fvqCjhN
  a owl:NamedIndividual, ns0:R8slTWVN8XRmdQLPdwah94G ;
  rdfs:label &quot;Kinect&quot; .

ns0:R9Ovq2YyVlXgECpi35j05QJ
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9VI6yjjGzaOMhDAPzJsfmm, ns0:Romia41vf0gHrAZY9omYP2 ;
  rdfs:label &quot;RightFoot&quot;^^xsd:string .

ns0:R9RuveO17UCi6BuCSD6NoU2
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7clnlX7s26pptjtiLeO0td, ns0:RDUDTwbCSJ5zcBWoxyd11NW ;
  rdfs:label &quot;LeftThigh&quot; .

ns0:R9UwqqamoKIJegyrwdX1nTb
  a owl:NamedIndividual, ns0:R983otLOmbKdlvcqklSMB19 ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R0SgxEikN3veQxWklldYBD, ns0:R7jobzXlEfQBfHeDCDjNVUy, ns0:R9ZWO4Z7D1qUy9BSZdTVwx0, ns0:RBNrVPVVMRUf2XH1tpnPzfR, ns0:RBmYCFYFX86OLWHftUSnx6k ;
  rdfs:label &quot;LeftArm&quot; .

ns0:R9VI6yjjGzaOMhDAPzJsfmm
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightAnkle&quot; .

ns0:R9ZWO4Z7D1qUy9BSZdTVwx0
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8pCCCg0jqYCKZxxeWrqGW9, ns0:RBTJrz13ycmXinbOh6ngNwL ;
  rdfs:label &quot;LeftUpperHand&quot; .

ns0:R9fnPK71GdwA2OSZNh79gEe
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightShoulder&quot; .

ns0:R9gKSRlwuR9FUWEuH8d5559
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R8UrFEJhDimFcfjyPdoebUC, ns0:RkMZ6rExjyHQcbtWYSbcXA ;
  rdfs:label &quot;RightUpperHand&quot; .

ns0:R9ibVKzPpSPxXwOTpij6QjH
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7UumAC9qXXJebRQO0todjH, ns0:RBSykoq0VLTnAOXgs7v1rWq ;
  rdfs:label &quot;LeftFoot&quot;^^xsd:string .

ns0:R9rfQVpxgQTVFha48wEw2b2
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R70VUwkfNQudZuLQLTcBkj4, ns0:RBr0fXknbJk1haSJ4hygPIK ;
  rdfs:label &quot;LeftClavicle&quot; .

ns0:R9w7LhIXU8KDsqWKWRyx5YS
  a owl:NamedIndividual, ns0:RC01Yem7PYyXCezkgGDNt2r ;
  rdfs:label &quot;WaveRight&quot; .

ns0:RBKQVMdAdWCdn63oa3gzx2b
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightHandTip&quot; .

ns0:RBNrVPVVMRUf2XH1tpnPzfR
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R70VUwkfNQudZuLQLTcBkj4, ns0:RNlMphAJnjg75K0fTqSQeK ;
  rdfs:label &quot;LeftUpperarm&quot; .

ns0:RBSqo6bya16Mf1WdPgNxnb8
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RCUW9DVR6m7CMvqhpsCBkC, ns0:RDOxhsRzKdRCOLmDU4XXZVf ;
  rdfs:label &quot;RightPelvis&quot; .

ns0:RBSykoq0VLTnAOXgs7v1rWq
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftAnkle&quot; .

ns0:RBTJrz13ycmXinbOh6ngNwL
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftWrist&quot; .

ns0:RBeGu5PVuoVh5pOCOYzDJhn
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R7clnlX7s26pptjtiLeO0td, ns0:RDOxhsRzKdRCOLmDU4XXZVf ;
  rdfs:label &quot;LeftPelvis&quot; .

ns0:RBmYCFYFX86OLWHftUSnx6k
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBTJrz13ycmXinbOh6ngNwL, ns0:RBmYCFYFX86OLWHftUSnx6k ;
  rdfs:label &quot;LeftThumb&quot; .

ns0:RBr0fXknbJk1haSJ4hygPIK
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;SpineShoulder&quot; .

ns0:RC32BfV0N6xkCby2gT5raIf
  a owl:NamedIndividual, ns0:RN8i1tTAmIaXrDFI5D2gNj ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R9RuveO17UCi6BuCSD6NoU2, ns0:R9ibVKzPpSPxXwOTpij6QjH, ns0:RC3Ai5za8Xf5h6AbeKJzdrh ;
  rdfs:label &quot;LeftLeg&quot; .

ns0:RC3Ai5za8Xf5h6AbeKJzdrh
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBSykoq0VLTnAOXgs7v1rWq, ns0:RDUDTwbCSJ5zcBWoxyd11NW ;
  rdfs:label &quot;LeftShin&quot; .

ns0:RCUW9DVR6m7CMvqhpsCBkC
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightHip&quot; .

ns0:RCY85dKTRJARQrRJmd2LKP3
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;SpineMid&quot; .

ns0:RCbAGRa1hdhc84Lp0je6NLY
  a owl:NamedIndividual, ns0:R8iUo8vGybVri2lwkJzE1Ho ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R7clnlX7s26pptjtiLeO0td, ns0:RCUW9DVR6m7CMvqhpsCBkC, ns0:RDccdNAuuw4RvFZvx5Sh91U, ns0:RNwmMjQ11rgWGQdQ8GLef7 ;
  rdfs:label &quot;Torso&quot; .

ns0:RCcZ0yuA4hYAyIVYHHh1com
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightKnee&quot; .

ns0:RCmx41tHdNJlL5phbrXZiCs
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBr0fXknbJk1haSJ4hygPIK, ns0:RCmx41tHdNJlL5phbrXZiCs ;
  rdfs:label &quot;Neck&quot; .

ns0:RCxFHPMmUE2MjQNw1Ze3jWY
  a owl:NamedIndividual, ns0:R9YjNpKXwfTT4MCfS3dDVs6 ;
  rdfs:label &quot;RightHandTopLeftOfRightElbow&quot; .

ns0:RD1gfTmf6FXgXq82OoiLkAR
  a owl:NamedIndividual, ns0:RN8i1tTAmIaXrDFI5D2gNj ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R8ablwrcaCY8BTQpjSGv4no, ns0:R9Ovq2YyVlXgECpi35j05QJ, ns0:RfAnN4XaUa4962LwH9uqOt ;
  rdfs:label &quot;RightLeg&quot; .

ns0:RDG1WZa81eNMwIH3T5KvdPi
  a owl:NamedIndividual, ns0:R8iUo8vGybVri2lwkJzE1Ho ;
  ns0:R86KAm2EwV7nUOuZ3TSqNW4 ns0:R8C0Ybzk41mAIPA0s9JQkfO, ns0:RCmx41tHdNJlL5phbrXZiCs ;
  rdfs:label &quot;Top&quot; .

ns0:RDOxhsRzKdRCOLmDU4XXZVf
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;HipCenter&quot; .

ns0:RDUDTwbCSJ5zcBWoxyd11NW
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftKnee&quot; .

ns0:RDccdNAuuw4RvFZvx5Sh91U
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RBr0fXknbJk1haSJ4hygPIK, ns0:RCY85dKTRJARQrRJmd2LKP3 ;
  rdfs:label &quot;UpperBack&quot; .

ns0:RNlMphAJnjg75K0fTqSQeK
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftElbow&quot; .

ns0:RNwmMjQ11rgWGQdQ8GLef7
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:RCY85dKTRJARQrRJmd2LKP3, ns0:RDOxhsRzKdRCOLmDU4XXZVf ;
  rdfs:label &quot;LowerBack&quot; .

ns0:RfAnN4XaUa4962LwH9uqOt
  a owl:NamedIndividual, ns0:R7broVR9cRDdVlh8QETrf1u ;
  ns0:RB7b9wwBsmGhi1HGHMnDblm ns0:R9VI6yjjGzaOMhDAPzJsfmm, ns0:RCcZ0yuA4hYAyIVYHHh1com ;
  rdfs:label &quot;RightShin&quot; .

ns0:RkMZ6rExjyHQcbtWYSbcXA
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightWrist&quot; .

ns0:Ro9qKTC8Jyi90nSO6YJ1s7
  a owl:NamedIndividual, ns0:R9YjNpKXwfTT4MCfS3dDVs6 ;
  rdfs:label &quot;RightHandTopRightOfRightElbow&quot; .

ns0:RoYWDvMPfCCZuYonbq8o5G
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;LeftHandTip&quot; .

ns0:Romia41vf0gHrAZY9omYP2
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightFoot&quot; .

ns0:RzjRNe9LUk8L85YYFjQWmK
  a owl:NamedIndividual, ns0:RDS4musmgMFYL9JwVmpQtR8 ;
  rdfs:label &quot;RightElbow&quot; .

</code></pre>
</div>