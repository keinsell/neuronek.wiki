In the context of our software application, "ingestion" refers to a critical element in the process of gathering data from users. Specifically, ingestion represents an individual instance of a substance entering the body. This data point includes the type of substance ingested, the method by which it was introduced into the body, and the precise date of ingestion. Understanding and accurately documenting this ingestion is crucial, as they form the basis of our data collection efforts, providing valuable insights into user interactions with different substances over time.



```rust
// https://github.com/keinsell/neuronek/blob/b90fde4abb5e7f52b3914537085cc99caca20d83/src/lib/orm/ingestion.rs#L7-L20
#[derive(Clone, Debug, PartialEq, DeriveEntityModel, Serialize, Deserialize)]
#[sea_orm(table_name = "ingestion")]
pub struct Model
{
    #[sea_orm(primary_key)]
    pub id: i32,
    pub substance_name: String,
    pub route_of_administration: String,
    #[sea_orm(column_type = "Float")]
    pub dosage: f32,
    pub ingested_at: DateTime,
    pub updated_at: DateTime,
    pub created_at: DateTime,
}
```

- [ ] Ingestion should contain notes
- [ ] Ingestion should contain the environment in which the compound was administrated
- [ ] Ingestion should be integrated with inventory