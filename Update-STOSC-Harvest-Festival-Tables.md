## Update harvest Festival Contributors


```py
import boto3
from collections import defaultdict
from decimal import Decimal
from colorama import init, Fore

# Initialize colorama
init(autoreset=True)

def get_member_code(member_string):
    """Extract member code from format 'J040-Jubin Kuriakose'"""
    if not member_string:
        return None
    return member_string.split('-')[0]

def get_member_name(member_string):
    """Extract member name from format 'J040-Jubin Kuriakose'"""
    if not member_string:
        return None
    return member_string.split('-', 1)[1].strip()

def get_winner_area(item):
    """Extract winner's area from the item"""
    return item.get('area', 'Unknown')

def populate_harvest_contributors():
    print(f"{Fore.CYAN}{'='*60}")
    print(f"{Fore.CYAN}Starting Harvest Contributors Population Process")
    print(f"{Fore.CYAN}{'='*60}\n")

    print(f"{Fore.YELLOW}⏳ Connecting to DynamoDB...")
    dynamodb = boto3.resource('dynamodb')

    source_table = dynamodb.Table('stosc_harvest_items')
    target_table = dynamodb.Table('stosc_harvest_contributors')
    print(f"{Fore.GREEN}✓ Connected successfully\n")

    # Scan all items from source table
    print(f"{Fore.YELLOW}⏳ Scanning source table 'stosc_harvest_items'...")
    response = source_table.scan()
    items = response['Items']
    print(f"{Fore.GREEN}✓ Retrieved {len(items)} items")

    # Handle pagination if needed
    page_count = 1
    while 'LastEvaluatedKey' in response:
        page_count += 1
        print(f"{Fore.YELLOW}⏳ Fetching page {page_count}...")
        response = source_table.scan(ExclusiveStartKey=response['LastEvaluatedKey'])
        items.extend(response['Items'])
        print(f"{Fore.GREEN}✓ Total items now: {len(items)}")

    print(f"{Fore.GREEN}✓ Completed scanning. Total items: {len(items)}\n")

    # Group items by contributor
    print(f"{Fore.YELLOW}⏳ Processing items and grouping by contributor...")
    contributors_data = defaultdict(lambda: {'items': [], 'total_contributed': 0, 'total_fetched': 0})

    items_with_contributors = 0
    items_without_contributors = 0

    for item in items:
        contributor = item.get('contributor', '').strip()

        if contributor:
            items_with_contributors += 1
            member_code = get_member_code(contributor)
            member_name = get_member_name(contributor)

            if not member_code or not member_name:
                print(f"{Fore.YELLOW}  ⚠ Skipping item {item.get('itemCode')} - invalid contributor format: {contributor}")
                continue

            item_cost = item.get('itemCost', 0)
            winning_bid = item.get('winning_bid', 0)
            winning_bidder = item.get('winning_bidder', '')
            bids_count = len(item.get('bids', []))
            winner_area = get_winner_area(item)

            # Determine winner display (use "NA" if no winner)
            if winning_bidder:
                winner_name = get_member_name(winning_bidder)
                winner_display = winner_name if winner_name else "NA"
            else:
                winner_display = "NA"

            # Add item to contributor's list
            contributors_data[member_code]['member_name'] = member_name
            contributors_data[member_code]['items'].append({
                'itemCode': item['itemCode'],
                'itemName': item['itemName'],
                'winner': winner_display,
                'winner_area': winner_area,
                'winning_bid': winning_bid,
                'bids': bids_count
            })
            contributors_data[member_code]['total_contributed'] += item_cost
            contributors_data[member_code]['total_fetched'] += winning_bid
        else:
            items_without_contributors += 1

    print(f"{Fore.GREEN}✓ Processing complete!")
    print(f"{Fore.CYAN}  • Items with contributors: {items_with_contributors}")
    print(f"{Fore.CYAN}  • Items without contributors: {items_without_contributors}")
    print(f"{Fore.CYAN}  • Unique contributors: {len(contributors_data)}\n")

    # Write to target table
    print(f"{Fore.YELLOW}⏳ Writing to 'stosc_harvest_contributors' table...")
    written_count = 0
    with target_table.batch_writer() as batch:
        for member_code, data in contributors_data.items():
            batch.put_item(
                Item={
                    'member_code': member_code,
                    'member_name': data['member_name'],
                    'items': data['items'],
                    'total_contributed': Decimal(str(data['total_contributed'])),
                    'total_fetched': Decimal(str(data['total_fetched']))
                }
            )
            written_count += 1
            if written_count % 10 == 0:
                print(f"{Fore.CYAN}  • Written {written_count}/{len(contributors_data)} records...")

    print(f"{Fore.GREEN}✓ Successfully wrote all records to target table\n")
    print(f"{Fore.CYAN}{'='*60}")
    print(f"{Fore.GREEN}✓ SUCCESS: Populated {len(contributors_data)} contributor records")
    print(f"{Fore.CYAN}{'='*60}")

if __name__ == '__main__':
    populate_harvest_contributors()
```

## Update harvest Festival Winners

```py
import boto3
from collections import defaultdict
from decimal import Decimal
from colorama import init, Fore

# Initialize colorama
init(autoreset=True)

def get_member_code(member_string):
    """Extract member code from format 'J040-Jubin Kuriakose'"""
    return member_string.split('-')[0]

def get_member_name(member_string):
    """Extract member name from format 'J040-Jubin Kuriakose'"""
    return member_string.split('-', 1)[1].strip()

def populate_harvest_winners():
    print(f"{Fore.CYAN}{'='*60}")
    print(f"{Fore.CYAN}Starting Harvest Winners Population Process")
    print(f"{Fore.CYAN}{'='*60}\n")

    print(f"{Fore.YELLOW}⏳ Connecting to DynamoDB...")
    dynamodb = boto3.resource('dynamodb')

    source_table = dynamodb.Table('stosc_harvest_items')
    target_table = dynamodb.Table('stosc_harvest_winners')
    print(f"{Fore.GREEN}✓ Connected successfully\n")

    # Scan all items from source table
    print(f"{Fore.YELLOW}⏳ Scanning source table 'stosc_harvest_items'...")
    response = source_table.scan()
    items = response['Items']
    print(f"{Fore.GREEN}✓ Retrieved {len(items)} items")

    # Handle pagination if needed
    page_count = 1
    while 'LastEvaluatedKey' in response:
        page_count += 1
        print(f"{Fore.YELLOW}⏳ Fetching page {page_count}...")
        response = source_table.scan(ExclusiveStartKey=response['LastEvaluatedKey'])
        items.extend(response['Items'])
        print(f"{Fore.GREEN}✓ Total items now: {len(items)}")

    print(f"{Fore.GREEN}✓ Completed scanning. Total items: {len(items)}\n")

    # Group items by winning bidder
    print(f"{Fore.YELLOW}⏳ Processing items and grouping by winner...")
    winners_data = defaultdict(lambda: {'items': [], 'total_bid': 0})

    items_with_winners = 0
    items_without_winners = 0

    for item in items:
        if 'winning_bidder' in item and item.get('winning_bidder'):
            items_with_winners += 1
            winning_bidder = item['winning_bidder']
            member_code = get_member_code(winning_bidder)
            member_name = get_member_name(winning_bidder)

            winning_bid = item.get('winning_bid', 0)
            bids_count = len(item.get('bids', []))

            # Add item to winner's list
            winners_data[member_code]['member_name'] = member_name
            winners_data[member_code]['items'].append({
                'itemCode': item['itemCode'],
                'itemName': item['itemName'],
                'contributor': item.get('contributor', ''),
                'winning_bid': winning_bid,
                'bids': bids_count
            })
            winners_data[member_code]['total_bid'] += winning_bid
        else:
            items_without_winners += 1

    print(f"{Fore.GREEN}✓ Processing complete!")
    print(f"{Fore.CYAN}  • Items with winners: {items_with_winners}")
    print(f"{Fore.CYAN}  • Items without winners: {items_without_winners}")
    print(f"{Fore.CYAN}  • Unique winners: {len(winners_data)}\n")

    # Write to target table
    print(f"{Fore.YELLOW}⏳ Writing to 'stosc_harvest_winners' table...")
    written_count = 0
    with target_table.batch_writer() as batch:
        for member_code, data in winners_data.items():
            batch.put_item(
                Item={
                    'member_code': member_code,
                    'member_name': data['member_name'],
                    'items': data['items'],
                    'total_bid': Decimal(str(data['total_bid']))
                }
            )
            written_count += 1
            if written_count % 10 == 0:
                print(f"{Fore.CYAN}  • Written {written_count}/{len(winners_data)} records...")

    print(f"{Fore.GREEN}✓ Successfully wrote all records to target table\n")
    print(f"{Fore.CYAN}{'='*60}")
    print(f"{Fore.GREEN}✓ SUCCESS: Populated {len(winners_data)} winner records")
    print(f"{Fore.CYAN}{'='*60}")

if __name__ == '__main__':
    populate_harvest_winners()
```