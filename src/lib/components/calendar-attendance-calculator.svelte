<script lang="ts">
import * as Card from "$lib/components/ui/card/index.js";
import { Input } from "$lib/components/ui/input/index.js";
import { Label } from "$lib/components/ui/label/index.js";
import { Button } from "$lib/components/ui/button/index.js";
import { Badge } from "$lib/components/ui/badge/index.js";
import { Separator } from "$lib/components/ui/separator/index.js";
import { Slider } from "$lib/components/ui/slider/index.js";
import { Checkbox } from "$lib/components/ui/checkbox/index.js";

// Calendar and date inputs
let startDate: string = '';
let endDate: string = '';
let lecturesPerDay: number = 6;
let targetAttendancePercentage: number = 75; // Fixed: back to single number

// Calculated values
let totalDays: number = 0;
let totalWorkingDays: number = 0;
let totalLectures: number = 0;
let requiredLectures: number = 0;
let requiredAttendancePercentage: number = 0;

// Holiday tracking
let markedHolidays: Set<string> = new Set();
let customHolidays: string[] = [];

// Common Indian holidays for reference
const commonHolidays = [
  { date: '2024-01-26', name: 'Republic Day' },
  { date: '2024-03-08', name: 'Holi' },
  { date: '2024-04-14', name: 'Ram Navami' },
  { date: '2024-08-15', name: 'Independence Day' },
  { date: '2024-08-19', name: 'Janmashtami' },
  { date: '2024-10-02', name: 'Gandhi Jayanti' },
  { date: '2024-10-12', name: 'Dussehra' },
  { date: '2024-11-01', name: 'Diwali' },
  { date: '2024-12-25', name: 'Christmas' }
];

// Reactive calculations
$: {
  if (startDate && endDate) {
    calculateWorkingDays();
  }
}

$: totalLectures = totalWorkingDays * lecturesPerDay;
$: requiredLectures = Math.ceil((totalLectures * targetAttendancePercentage) / 100); // Fixed: use number directly
$: requiredAttendancePercentage = totalLectures > 0 ? (requiredLectures / totalLectures) * 100 : 0;

function calculateWorkingDays() {
  if (!startDate || !endDate) return;
  
  const start = new Date(startDate);
  const end = new Date(endDate);
  
  if (start > end) return;
  
  totalDays = Math.ceil((end.getTime() - start.getTime()) / (1000 * 60 * 60 * 24)) + 1;
  
  let workingDays = 0;
  const currentDate = new Date(start);
  
  while (currentDate <= end) {
    const dayOfWeek = currentDate.getDay();
    const dateString = currentDate.toISOString().split('T')[0];
    
    // Skip Sundays (0) and marked holidays
    if (dayOfWeek !== 0 && !markedHolidays.has(dateString)) {
      workingDays++;
    }
    
    currentDate.setDate(currentDate.getDate() + 1);
  }
  
  totalWorkingDays = workingDays;
}

function toggleHoliday(dateString: string) {
  if (markedHolidays.has(dateString)) {
    markedHolidays.delete(dateString);
  } else {
    markedHolidays.add(dateString);
  }
  markedHolidays = new Set(markedHolidays);
  calculateWorkingDays();
}

function addCustomHoliday() {
  const holidayDate = prompt("Enter holiday date (YYYY-MM-DD):");
  if (holidayDate && /^\d{4}-\d{2}-\d{2}$/.test(holidayDate)) {
    customHolidays = [...customHolidays, holidayDate];
    markedHolidays.add(holidayDate);
    markedHolidays = new Set(markedHolidays);
    calculateWorkingDays();
  }
}

function resetCalculator() {
  startDate = '';
  endDate = '';
  lecturesPerDay = 6;
  targetAttendancePercentage = 75; // Fixed: reset as number
  markedHolidays = new Set();
  customHolidays = [];
}

function getAttendanceColor(percentage: number): string {
  if (percentage >= 75) return "text-green-600";
  if (percentage >= 65) return "text-yellow-600";
  return "text-red-600";
}

function getDateRange(): string[] {
  if (!startDate || !endDate) return [];
  
  const dates: string[] = [];
  const start = new Date(startDate);
  const end = new Date(endDate);
  const currentDate = new Date(start);
  
  while (currentDate <= end) {
    dates.push(currentDate.toISOString().split('T')[0]);
    currentDate.setDate(currentDate.getDate() + 1);
  }
  
  return dates;
}

function formatDate(dateString: string): string {
  const date = new Date(dateString);
  return date.toLocaleDateString('en-IN', { 
    weekday: 'short', 
    day: '2-digit', 
    month: 'short' 
  });
}

function isWeekend(dateString: string): boolean {
  const date = new Date(dateString);
  return date.getDay() === 0; // Sunday
}

function isHoliday(dateString: string): boolean {
  return markedHolidays.has(dateString) || 
         commonHolidays.some(h => h.date === dateString);
}

function getHolidayName(dateString: string): string {
  const holiday = commonHolidays.find(h => h.date === dateString);
  return holiday ? holiday.name : 'Custom Holiday';
}

// Fixed: Event handler functions with proper typing
function handleRemoveCustomHoliday(holiday: string) {
  customHolidays = customHolidays.filter(h => h !== holiday);
  markedHolidays.delete(holiday);
  markedHolidays = new Set(markedHolidays);
  calculateWorkingDays();
}

function handlePrint() {
  if (typeof window !== 'undefined') {
    window.print();
  }
}
</script>

<div class="space-y-6">
  <div class="text-center space-y-2">
    <h2 class="text-2xl font-bold">Calendar-Based Attendance Planner</h2>
    <p class="text-muted-foreground">Plan your semester attendance using date ranges and working days</p>
  </div>

  <!-- Date Range Selection -->
  <Card.Root>
    <Card.Header>
      <Card.Title class="flex items-center gap-2">
        <svg class="h-5 w-5 text-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 002 2z" />
        </svg>
        Semester Date Range
      </Card.Title>
      <Card.Description>Select your semester start and end dates</Card.Description>
    </Card.Header>
    <Card.Content class="space-y-4">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="space-y-2">
          <Label for="start-date">Start Date</Label>
          <Input
            id="start-date"
            type="date"
            bind:value={startDate}
          />
        </div>
        <div class="space-y-2">
          <Label for="end-date">End Date</Label>
          <Input
            id="end-date"
            type="date"
            bind:value={endDate}
            min={startDate}
          />
        </div>
      </div>
      
      <div class="space-y-2">
        <Label for="lectures-per-day">Lectures Per Day</Label>
        <Input
          id="lectures-per-day"
          type="number"
          placeholder="e.g., 6 or 8"
          bind:value={lecturesPerDay}
          min="1"
          max="12"
        />
      </div>

      {#if startDate && endDate}
        <div class="p-4 bg-muted/30 rounded-lg">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 text-center">
            <div>
              <div class="text-lg font-bold text-blue-600">{totalDays}</div>
              <div class="text-xs text-muted-foreground">Total Days</div>
            </div>
            <div>
              <div class="text-lg font-bold text-green-600">{totalWorkingDays}</div>
              <div class="text-xs text-muted-foreground">Working Days</div>
            </div>
            <div>
              <div class="text-lg font-bold text-purple-600">{totalDays - totalWorkingDays}</div>
              <div class="text-xs text-muted-foreground">Holidays + Sundays</div>
            </div>
            <div>
              <div class="text-lg font-bold text-primary">{totalLectures}</div>
              <div class="text-xs text-muted-foreground">Total Lectures</div>
            </div>
          </div>
        </div>
      {/if}
    </Card.Content>
  </Card.Root>

  <!-- Holiday Management -->
  {#if startDate && endDate}
    <Card.Root>
      <Card.Header>
        <Card.Title>Holiday Management</Card.Title>
        <Card.Description>Mark holidays and college closure days</Card.Description>
      </Card.Header>
      <Card.Content class="space-y-4">
        <div class="flex gap-2">
          <Button variant="outline" size="sm" onclick={addCustomHoliday}>
            Add Custom Holiday
          </Button>
          <Badge variant="secondary">{markedHolidays.size} holidays marked</Badge>
        </div>

        <!-- Common Holidays -->
        <div class="space-y-2">
          <h4 class="font-medium">Common Holidays (within date range)</h4>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-2">
            {#each commonHolidays.filter(h => {
              const holidayDate = new Date(h.date);
              const start = new Date(startDate);
              const end = new Date(endDate);
              return holidayDate >= start && holidayDate <= end;
            }) as holiday}
              <div class="flex items-center space-x-2 p-2 border rounded">
                <Checkbox
                  checked={markedHolidays.has(holiday.date)}
                  onCheckedChange={(checked) => toggleHoliday(holiday.date)}
                />
                <div class="flex-1">
                  <div class="text-sm font-medium">{holiday.name}</div>
                  <div class="text-xs text-muted-foreground">{formatDate(holiday.date)}</div>
                </div>
              </div>
            {/each}
          </div>
        </div>

        <!-- Custom Holidays -->
        {#if customHolidays.length > 0}
          <div class="space-y-2">
            <h4 class="font-medium">Custom Holidays</h4>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-2">
              {#each customHolidays as holiday}
                <div class="flex items-center justify-between p-2 border rounded">
                  <span class="text-sm">{formatDate(holiday)}</span>
                  <Button 
                    variant="outline" 
                    size="sm" 
                    onclick={() => handleRemoveCustomHoliday(holiday)}
                  >
                    Remove
                  </Button>
                </div>
              {/each}
            </div>
          </div>
        {/if}
      </Card.Content>
    </Card.Root>
  {/if}

  <!-- Attendance Target -->
  {#if totalLectures > 0}
    <Card.Root>
      <Card.Header>
        <Card.Title>Attendance Target</Card.Title>
        <Card.Description>Adjust your target attendance percentage</Card.Description>
      </Card.Header>
      <Card.Content class="space-y-6">
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <Label>Target Attendance Percentage</Label>
            <Badge variant="outline" class={getAttendanceColor(targetAttendancePercentage)}>
              {targetAttendancePercentage}%
            </Badge>
          </div>
          
          <div class="px-2">
            <Slider
              bind:value={targetAttendancePercentage}
              min={50}
              max={100}
              step={5}
              class="w-full"
            />
            <div class="flex justify-between text-xs text-muted-foreground mt-1">
              <span>50%</span>
              <span>75% (Minimum)</span>
              <span>100%</span>
            </div>
          </div>
        </div>

        <Separator />

        <!-- Results -->
        <div class="space-y-4">
          <h4 class="font-semibold">Attendance Requirements</h4>
          
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="p-4 bg-primary/5 rounded-lg border text-center">
              <div class="text-2xl font-bold text-primary">{totalLectures}</div>
              <div class="text-sm text-muted-foreground">Total Lectures</div>
            </div>
            
            <div class="p-4 bg-green-50 rounded-lg border text-center">
              <div class="text-2xl font-bold text-green-600">{requiredLectures}</div>
              <div class="text-sm text-muted-foreground">Required to Attend</div>
            </div>
            
            <div class="p-4 bg-red-50 rounded-lg border text-center">
              <div class="text-2xl font-bold text-red-600">{totalLectures - requiredLectures}</div>
              <div class="text-sm text-muted-foreground">Can Skip</div>
            </div>
          </div>

          <!-- Detailed Breakdown -->
          <div class="p-4 bg-muted/30 rounded-lg">
            <h5 class="font-medium mb-3">Detailed Breakdown</h5>
            <div class="grid grid-cols-2 gap-4 text-sm">
              <div>
                <span class="text-muted-foreground">Semester Duration:</span>
                <span class="font-medium ml-2">{totalDays} days</span>
              </div>
              <div>
                <span class="text-muted-foreground">Working Days:</span>
                <span class="font-medium ml-2">{totalWorkingDays} days</span>
              </div>
              <div>
                <span class="text-muted-foreground">Lectures per Day:</span>
                <span class="font-medium ml-2">{lecturesPerDay}</span>
              </div>
              <div>
                <span class="text-muted-foreground">Target Percentage:</span>
                <span class="font-medium ml-2">{targetAttendancePercentage}%</span>
              </div>
              <div>
                <span class="text-muted-foreground">Required Lectures:</span>
                <span class="font-medium ml-2">{requiredLectures} out of {totalLectures}</span>
              </div>
              <div>
                <span class="text-muted-foreground">Flexibility:</span>
                <span class="font-medium ml-2">{((totalLectures - requiredLectures) / totalLectures * 100).toFixed(1)}% can skip</span>
              </div>
            </div>
          </div>

          <!-- Recommendations -->
          <div class="p-4 rounded-lg border-l-4 {targetAttendancePercentage >= 75 ? 'border-green-500 bg-green-50' : targetAttendancePercentage >= 65 ? 'border-yellow-500 bg-yellow-50' : 'border-red-500 bg-red-50'}">
            <h5 class="font-medium mb-2">
              {#if targetAttendancePercentage >= 75}
                ✅ Excellent Attendance Plan
              {:else if targetAttendancePercentage >= 65}
                ⚠️ Moderate Attendance Plan
              {:else}
                ❌ Low Attendance Plan
              {/if}
            </h5>
            <p class="text-sm">
              {#if targetAttendancePercentage >= 75}
                You're planning for excellent attendance! You need to attend {requiredLectures} lectures out of {totalLectures}, giving you flexibility to miss {totalLectures - requiredLectures} lectures if needed.
              {:else if targetAttendancePercentage >= 65}
                Your attendance is above average but below the recommended 75%. Consider increasing your target to ensure better academic standing.
              {:else}
                Your attendance target is below recommended levels. Most institutions require at least 75% attendance for exam eligibility.
              {/if}
            </p>
          </div>
        </div>
      </Card.Content>
    </Card.Root>
  {/if}

  <!-- Action Buttons -->
  <div class="flex gap-4">
    <Button variant="outline" onclick={resetCalculator}>
      Reset Calculator
    </Button>
    <Button variant="outline" onclick={handlePrint}>
      Print Plan
    </Button>
  </div>
</div>