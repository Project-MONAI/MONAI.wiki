# Example Coding Endoscope Device Output

This example encodes a frame in the set of surgical data in supplementary table 1 in this paper, [Heidelberg Colorectal Data Set for Surgical Data Science in the Sensor Operating Room](https://arxiv.org/ftp/arxiv/papers/2005/2005.03501.pdf). [This FHIR example](https://www.hl7.org/fhir/observation-example-sample-data.json.html) is used as a reference source.

It combines the observations made across four devices; the endoscope, the thermoflator, the OR lights, and the endoscopic light source. This could be organized in several different ways; I chose to represent this as a bundle.

    {
        "resourceType": "Bundle",
        "id": "frame0",
        "meta": {
            "lastUpdated": "2020-08-01T08:00:00-04:00"
        },
        "type": "batch",
        "entry": [
            {
                "resourceType": "Observation",
                "id": "endoscope_frame0",
                "text": {
                    "status": "generated",
                    "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>(human readable text)</p></div>"
                },
                "status": "final",
                "category": [
                    {
                        "coding": [
                            {
                                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                                "code": "procedure",
                                "display": "Procedure"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "urn:oid:2.16.840.1.113883.6.24",
                            "code": "(appropriate code for endoscope)",
                            "display": "(appropriate label for endoscope)"
                        }
                    ]
                },
                "subject": {
                    "reference": "Patient/12345678",
                    "display": "SMITH, J (ID:12345678)"
                },
                "effectiveDateTime": "2020-08-01T08:00:00-04:00",
                "performer": [
                    {
                        "reference": "Practitioner/87654321",
                        "display": "DOE, J"
                    }
                ],
                "device": {
                    "display": "Endoscope"
                },
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for white balance)",
                                    "display": "(MDC description for white balance)"
                                }
                            ]
                        },
                        "valueInteger": 0
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for gains)",
                                    "display": "(MDC description for gains)"
                                }
                            ]
                        },
                        "valueInteger": -1
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for exposure index)",
                                    "display": "(MDC description for exposure index)"
                                }
                            ]
                        },
                        "valueInteger": -1
                    }
                }
            },
            {
                "resourceType": "Observation",
                "id": "thermoflator_frame0",
                "text": {
                    "status": "generated",
                    "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>(human readable text)</p></div>"
                },
                "status": "final",
                "category": [
                    {
                        "coding": [
                            {
                                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                                "code": "procedure",
                                "display": "Procedure"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "urn:oid:2.16.840.1.113883.6.24",
                            "code": "(appropriate code for thermoflator)",
                            "display": "(appropriate label for thermoflator)"
                        }
                    ]
                },
                "subject": {
                    "reference": "Patient/12345678",
                    "display": "SMITH, J (ID:12345678)"
                },
                "effectiveDateTime": "2020-08-01T08:00:00-04:00",
                "performer": [
                    {
                        "reference": "Practitioner/87654321",
                        "display": "DOE, J"
                    }
                ],
                "device": {
                    "display": "Thermoflator"
                },
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for current gas flowrate)",
                                    "display": "(MDC description for current gas flowrate)"
                                }
                            ]
                        },
                        "valueInteger": 115
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for target gas flowrate)",
                                    "display": "(MDC description for target gas flowrate)"
                                }
                            ]
                        },
                        "valueInteger": 160
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for current gas pressure)",
                                    "display": "(MDC description for current gas pressure)"
                                }
                            ]
                        },
                        "valueInteger": 9
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for target gas pressure)",
                                    "display": "(MDC description for target gas pressure)"
                                }
                            ]
                        },
                        "valueInteger": 15
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for used gas volume)",
                                    "display": "(MDC description for used gas volume)"
                                }
                            ]
                        },
                        "valueInteger": 42
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for gas supply pressure)",
                                    "display": "(MDC description for gas supply pressure)"
                                }
                            ]
                        },
                        "valueInteger": 670
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for device on)",
                                    "display": "(MDC description for device on)"
                                }
                            ]
                        },
                        "valueInteger": 0
                    }
                }
            }
            {
                "resourceType": "Observation",
                "id": "orlights_frame0",
                "text": {
                    "status": "generated",
                    "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>(human readable text)</p></div>"
                },
                "status": "final",
                "category": [
                    {
                        "coding": [
                            {
                                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                                "code": "procedure",
                                "display": "Procedure"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "urn:oid:2.16.840.1.113883.6.24",
                            "code": "(appropriate code for or lights)",
                            "display": "(appropriate label for or lights)"
                        }
                    ]
                },
                "subject": {
                    "reference": "Patient/12345678",
                    "display": "SMITH, J (ID:12345678)"
                },
                "effectiveDateTime": "2020-08-01T08:00:00-04:00",
                "performer": [
                    {
                        "reference": "Practitioner/87654321",
                        "display": "DOE, J"
                    }
                ],
                "device": {
                    "display": "OR Lights"
                },
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for all lights off)",
                                    "display": "(MDC description for all lights off)"
                                }
                            ]
                        },
                        "valueInteger": 0
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for intensity light 1)",
                                    "display": "(MDC description for intensity light 1)"
                                }
                            ]
                        },
                        "valueInteger": 100
                    },
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for intensity light 2)",
                                    "display": "(MDC description for intensity light 2)"
                                }
                            ]
                        },
                        "valueInteger": 100
                    }
                }
            }
            {
                "resourceType": "Observation",
                "id": "endoscopiclightsource_frame0",
                "text": {
                    "status": "generated",
                    "div": "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p>(human readable text)</p></div>"
                },
                "status": "final",
                "category": [
                    {
                        "coding": [
                            {
                                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                                "code": "procedure",
                                "display": "Procedure"
                            }
                        ]
                    }
                ],
                "code": {
                    "coding": [
                        {
                            "system": "urn:oid:2.16.840.1.113883.6.24",
                            "code": "(appropriate code for endoscopic light source)",
                            "display": "(appropriate label for endoscopic light source)"
                        }
                    ]
                },
                "subject": {
                    "reference": "Patient/12345678",
                    "display": "SMITH, J (ID:12345678)"
                },
                "effectiveDateTime": "2020-08-01T08:00:00-04:00",
                "performer": [
                    {
                        "reference": "Practitioner/87654321",
                        "display": "DOE, J"
                    }
                ],
                "device": {
                    "display": "Endoscopic Light Source"
                },
                "component": [
                    {
                        "code": {
                            "coding": [
                                {
                                    "system": "urn:oid:2.16.840.1.113883.6.24",
                                    "code": "(MDC code for intensity)",
                                    "display": "(MDC description for intensity)"
                                }
                            ]
                        },
                        "valueInteger": 5
                    }
                }
            }

        ]
    }

# FHIR Libraries

* [SMART on FHIR Python client](https://github.com/smart-on-fhir/client-py), [SMART FHIR Parser in Python](https://github.com/smart-on-fhir/fhir-parser): Flexible Python client for FHIR servers supporting the SMART on FHIR protocol
* [Python FHIR library](https://pypi.org/project/fhir/): HL7 FHIR Reference in Python
* [fhir-py](https://github.com/beda-software/fhir-py): This package provides an API for CRUD operations over FHIR resources
* [HAPI](https://github.com/jamesagnew/hapi-fhir): HAPI Java FHIR library
* [DotNet FHIR Client](https://github.com/FirelyTeam/fhir-net-api): Reference client with branches supporting each version of FHIR

## Sources:
* [Open Source FHIR implementations](https://wiki.hl7.org/Open_Source_FHIR_implementations)
* [LET’S BUILD python library for FHIR](https://www.devdays.com/wp-content/uploads/2019/12/Ilya-Beda-Python-FHIR-Library-_-DevDays-2019-Amsterdam.pdf)
