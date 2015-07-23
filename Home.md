Why do you need this bundle.

Let's say you have related entities - product and productHistoricPrice, which holds an information about product's price in any day in the past. Relation is one-to-many, and entities are described like this:

`    /**`
     `* @ORM\Entity`
     `*/`
    `class Product`
    `{`

        `/**`
         `* @ORM\OneToMany(targetEntity="ProductHistoricPrice", mappedBy="product", indexBy="date")`
         `*/`

        `protected $historicPrices;`

        `public function __construct()`
        `{`
            `$this->historicPrices = new Doctrine\Common\Collections\ArrayCollection();`
        `}`
...
        `public function getPriceByDate($date) {`

            `return $this->historicPrices[$date];`
        `}`
    `}`
