<script lang="ts">
import * as Card from "$lib/components/ui/card/index.js";
import { Input } from "$lib/components/ui/input/index.js";
import { Label } from "$lib/components/ui/label/index.js";
import { Button } from "$lib/components/ui/button/index.js";
import { Badge } from "$lib/components/ui/badge/index.js";
import { Separator } from "$lib/components/ui/separator/index.js";
  import { Info } from "lucide-svelte";
// Using simple SVG icons instead of lucide since we're in Svelte environment

// Current attendance data
let totalLectures = 0;
let presentLectures = 0;
let currentAttendance = 0;

// Future planning data
let workingDays = 0;
let lecturesPerDay = 6; // Default value
let attendLectures = 0;

// Calculated future data
let totalFutureLectures = 0;
let futureAttendance = 0;
let futureAttendancePercentage = 0;

// Reactive calculations
$: currentAttendance = totalLectures > 0 ? (presentLectures / totalLectures) * 100 : 0;
$: totalFutureLectures = workingDays * lecturesPerDay;
$: futurePresentLectures = workingDays * attendLectures;
$: totalLecturesAfterFuture = totalLectures + totalFutureLectures;
$: totalPresentAfterFuture = presentLectures + futurePresentLectures;
$: futureAttendancePercentage = totalLecturesAfterFuture > 0 
  ? (totalPresentAfterFuture / totalLecturesAfterFuture) * 100 
  : 0;

// Input validation and calculations
function calculateCurrentAttendance() {
  if (totalLectures > 0 && presentLectures <= totalLectures) {
    currentAttendance = (presentLectures / totalLectures) * 100;
  }
}

// Helper functions
function getAttendanceColor(percentage: number): string {
  if (percentage >= 75) return "bg-green-500";
  if (percentage >= 65) return "bg-yellow-500";
  return "bg-red-500";
}

function getAttendanceStatus(percentage: number): string {
  if (percentage >= 75) return "Good";
  if (percentage >= 65) return "Warning";
  return "Critical";
}

function resetCalculator() {
  totalLectures = 0;
  presentLectures = 0;
  workingDays = 0;
  lecturesPerDay = 6;
  attendLectures = 0;
  currentAttendance = 0;
  futureAttendancePercentage = 0;
}
</script>

<div class="grid gap-6 md:grid-cols-1 lg:grid-cols-2">
  <!-- Current Attendance Card -->
  <Card.Root>
    <Card.Header class="space-y-1">
      <Card.Title class="flex items-center gap-2">
        <svg class="h-5 w-5 text-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z" />
        </svg>
        Current Attendance
      </Card.Title>
      <Card.Description>
        Enter your current lecture statistics to calculate attendance percentage
      </Card.Description>
    </Card.Header>
    <Card.Content class="space-y-4">
      <div class="grid grid-cols-2 gap-4">
        <div class="space-y-2">
          <Label for="total-lectures">Total Lectures</Label>
          <Input
            id="total-lectures"
            type="number"
            placeholder="e.g., 100"
            bind:value={totalLectures}
            min="0"
          />
        </div>
        <div class="space-y-2">
          <Label for="present-lectures">Present Lectures</Label>
          <Input
            id="present-lectures"
            type="number"
            placeholder="e.g., 85"
            bind:value={presentLectures}
            min="0"
            max={totalLectures}
          />
        </div>
      </div>
      
      {#if totalLectures > 0}
        <div class="mt-6 p-4 bg-muted/50 rounded-lg">
          <div class="flex items-center justify-between mb-2">
            <span class="text-sm font-medium">Current Attendance</span>
            <Badge variant={currentAttendance >= 75 ? "default" : currentAttendance >= 65 ? "secondary" : "destructive"}>
              {getAttendanceStatus(currentAttendance)}
            </Badge>
          </div>
          <div class="space-y-2">
            <div class="flex justify-between text-sm">
              <span>Percentage</span>
              <span class="font-bold">{currentAttendance.toFixed(2)}%</span>
            </div>
            <div class="w-full bg-secondary rounded-full h-2">
              <div 
                class="h-2 rounded-full transition-all duration-300 {getAttendanceColor(currentAttendance)}" 
                style="width: {Math.min(currentAttendance, 100)}%"
              ></div>
            </div>
            <div class="flex justify-between text-xs text-muted-foreground">
              <span>Present: {presentLectures}</span>
              <span>Absent: {totalLectures - presentLectures}</span>
            </div>
          </div>
        </div>

        {#if currentAttendance < 75}
          <div class="border-orange-200 bg-orange-50 border rounded-lg p-4">
            <div class="flex items-start gap-3">
              <Info class="h-4 w-4 text-orange-600 mt-0.5" />
              <div>
                <h4 class="font-medium text-orange-800">Attendance Alert</h4>
                <p class="text-sm text-orange-700 mt-1">
                  {#if currentAttendance < 65}
                    Your attendance is critically low. You need to attend more lectures to improve.
                  {:else}
                    Your attendance is below the recommended 75%. Consider attending more lectures.
                  {/if}
                </p>
              </div>
            </div>
          </div>
        {/if}
      {/if}
    </Card.Content>
  </Card.Root>

  <!-- Future Attendance Planning Card -->
  <Card.Root>
    <Card.Header class="space-y-1">
      <Card.Title class="flex items-center gap-2">
        <svg class="h-5 w-5 text-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
        </svg>
        Future Attendance Planning
      </Card.Title>
      <Card.Description>
        Plan your upcoming attendance to reach your target percentage
      </Card.Description>
    </Card.Header>
    <Card.Content class="space-y-4">
      <div class="grid grid-cols-1 gap-4">
        <div class="space-y-2">
          <Label for="working-days" class="flex items-center gap-2">
            <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
            Working Days
          </Label>
          <Input
            id="working-days"
            type="number"
            placeholder="e.g., 30"
            bind:value={workingDays}
            min="0"
          />
        </div>
        
        <div class="space-y-2">
          <Label for="lectures-per-day" class="flex items-center gap-2">
            <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
            Lectures Per Day
          </Label>
          <Input
            id="lectures-per-day"
            type="number"
            placeholder="e.g., 6 or 8"
            bind:value={lecturesPerDay}
            min="1"
            max="12"
          />
        </div>
        
        <div class="space-y-2">
          <Label for="attend-lectures" class="flex items-center gap-2">
            <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />
            </svg>
            Lectures Per Day You Plan to Attend
          </Label>
          <Input
            id="attend-lectures"
            type="number"
            placeholder="e.g., 6 or 8"
            bind:value={attendLectures}
            min="0"
            max={lecturesPerDay}
          />
          {#if lecturesPerDay > 0}
            <p class="text-xs text-muted-foreground">
              Out of {lecturesPerDay} lectures per day, you plan to attend {attendLectures}
            </p>
          {/if}
          {#if totalFutureLectures > 0}
            <p class="text-xs text-muted-foreground mt-2">
              <strong>Calculation:</strong> {workingDays} days × {attendLectures} lectures per day = {futurePresentLectures} total future present lectures
            </p>
            <p class="text-xs text-blue-600">
              <strong>Verification:</strong> Current Present ({presentLectures}) + Future Present ({futurePresentLectures}) = Total Present ({totalPresentAfterFuture})
            </p>
          {/if}
        </div>
      </div>

      {#if workingDays > 0 && totalLectures > 0}
        <Separator />
        <div class="space-y-4">
          <h4 class="font-medium">Future Attendance Projection</h4>
          
          <div class="grid grid-cols-2 gap-4 text-sm">
            <div class="space-y-1">
              <p class="text-muted-foreground">Current Lectures</p>
              <p class="font-bold">{totalLectures}</p>
            </div>
            <div class="space-y-1">
              <p class="text-muted-foreground">Future Lectures</p>
              <p class="font-bold">{totalFutureLectures}</p>
            </div>
            <div class="space-y-1">
              <p class="text-muted-foreground">Total After Future</p>
              <p class="font-bold text-primary">{totalLecturesAfterFuture}</p>
            </div>
            <div class="space-y-1">
              <p class="text-muted-foreground">Current Present</p>
              <p class="font-bold">{presentLectures}</p>
            </div>
            <div class="space-y-1">
              <p class="text-muted-foreground">Future Present</p>
              <p class="font-bold">{futurePresentLectures}</p>
            </div>
            <div class="space-y-1">
              <p class="text-muted-foreground">Total Present After</p>
              <p class="font-bold text-primary">{totalPresentAfterFuture}</p>
            </div>
          </div>

          <div class="p-4 bg-muted/50 rounded-lg">
            <div class="flex items-center justify-between mb-2">
              <span class="text-sm font-medium">Projected Attendance</span>
              <Badge variant={futureAttendancePercentage >= 75 ? "default" : futureAttendancePercentage >= 65 ? "secondary" : "destructive"}>
                {getAttendanceStatus(futureAttendancePercentage)}
              </Badge>
            </div>
            <div class="space-y-2">
              <div class="flex justify-between text-sm">
                <span>Projected Percentage</span>
                <span class="font-bold">{futureAttendancePercentage.toFixed(2)}%</span>
              </div>
              <div class="w-full bg-secondary rounded-full h-2">
                <div 
                  class="h-2 rounded-full transition-all duration-300 {getAttendanceColor(futureAttendancePercentage)}" 
                  style="width: {Math.min(futureAttendancePercentage, 100)}%"
                ></div>
              </div>
              <div class="flex justify-between text-xs text-muted-foreground">
                <span>Total Present: {totalPresentAfterFuture}</span>
                <span>Total Absent: {totalLecturesAfterFuture - totalPresentAfterFuture}</span>
              </div>
            </div>
          </div>

          {#if futureAttendancePercentage >= 75}
            <div class="border-green-200 bg-green-50 border rounded-lg p-4">
              <div class="flex items-start gap-3">
                <svg class="h-4 w-4 text-green-600 mt-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
                </svg>
                <div>
                  <h4 class="font-medium text-green-800">Great Planning!</h4>
                  <p class="text-sm text-green-700 mt-1">
                    Your projected attendance looks good. Keep up the consistent attendance!
                  </p>
                </div>
              </div>
            </div>
          {:else if futureAttendancePercentage >= 65}
            <div class="border-yellow-200 bg-yellow-50 border rounded-lg p-4">
              <div class="flex items-start gap-3">
                <svg class="h-4 w-4 text-yellow-600 mt-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                <div>
                  <h4 class="font-medium text-yellow-800">Needs Improvement</h4>
                  <p class="text-sm text-yellow-700 mt-1">
                    Consider attending more lectures to reach the recommended 75% attendance.
                  </p>
                </div>
              </div>
            </div>
          {:else}
            <div class="border-red-200 bg-red-50 border rounded-lg p-4">
              <div class="flex items-start gap-3">
                <svg class="h-4 w-4 text-red-600 mt-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                <div>
                  <h4 class="font-medium text-red-800">Action Required</h4>
                  <p class="text-sm text-red-700 mt-1">
                    You need to attend significantly more lectures to improve your attendance percentage.
                  </p>
                </div>
              </div>
            </div>
          {/if}
        </div>
      {/if}
    </Card.Content>
  </Card.Root>
</div>

<!-- Summary Statistics -->
{#if totalLectures > 0 && workingDays > 0}
  <Card.Root class="mt-6">
    <Card.Header>
      <Card.Title>Attendance Comparison</Card.Title>
      <Card.Description>Current vs Future projected attendance analysis</Card.Description>
    </Card.Header>
    <Card.Content>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Current Stats -->
        <div class="space-y-4">
          <h4 class="font-semibold text-lg border-b pb-2">Current Attendance</h4>
          <div class="grid grid-cols-2 gap-4">
            <div class="text-center p-4 bg-muted/30 rounded-lg">
              <div class="text-xl font-bold text-blue-600">{totalLectures}</div>
              <div class="text-xs text-muted-foreground">Total Lectures</div>
            </div>
            <div class="text-center p-4 bg-muted/30 rounded-lg">
              <div class="text-xl font-bold text-green-600">{presentLectures}</div>
              <div class="text-xs text-muted-foreground">Present</div>
            </div>
            <div class="text-center p-4 bg-muted/30 rounded-lg">
              <div class="text-xl font-bold text-red-600">{totalLectures - presentLectures}</div>
              <div class="text-xs text-muted-foreground">Absent</div>
            </div>
            <div class="text-center p-4 bg-muted/30 rounded-lg">
              <div class="text-xl font-bold text-primary">{currentAttendance.toFixed(1)}%</div>
              <div class="text-xs text-muted-foreground">Percentage</div>
            </div>
          </div>
        </div>

        <!-- Future Projected Stats -->
        <div class="space-y-4">
          <h4 class="font-semibold text-lg border-b pb-2">After Future Planning</h4>
          <div class="grid grid-cols-2 gap-4">
            <div class="text-center p-4 bg-primary/5 rounded-lg border">
              <div class="text-xl font-bold text-blue-600">{totalLecturesAfterFuture}</div>
              <div class="text-xs text-muted-foreground">Total Lectures</div>
            </div>
            <div class="text-center p-4 bg-primary/5 rounded-lg border">
              <div class="text-xl font-bold text-green-600">{totalPresentAfterFuture}</div>
              <div class="text-xs text-muted-foreground">Present</div>
            </div>
            <div class="text-center p-4 bg-primary/5 rounded-lg border">
              <div class="text-xl font-bold text-red-600">{totalLecturesAfterFuture - totalPresentAfterFuture}</div>
              <div class="text-xs text-muted-foreground">Absent</div>
            </div>
            <div class="text-center p-4 bg-primary/5 rounded-lg border">
              <div class="text-xl font-bold text-primary">{futureAttendancePercentage.toFixed(1)}%</div>
              <div class="text-xs text-muted-foreground">Percentage</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Change Analysis -->
      <div class="mt-6 p-4 bg-gradient-to-r from-primary/5 to-primary/10 rounded-lg border">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-center">
          <div>
            <div class="text-lg font-bold text-blue-600">+{totalFutureLectures}</div>
            <div class="text-sm text-muted-foreground">Additional Lectures</div>
          </div>
          <div>
            <div class="text-lg font-bold text-green-600">+{futurePresentLectures}</div>
            <div class="text-sm text-muted-foreground">Planned Attendance</div>
          </div>
          <div>
            <div class="text-lg font-bold {futureAttendancePercentage > currentAttendance ? 'text-green-600' : 'text-red-600'}">
              {futureAttendancePercentage > currentAttendance ? '+' : ''}{(futureAttendancePercentage - currentAttendance).toFixed(1)}%
            </div>
            <div class="text-sm text-muted-foreground">Attendance Change</div>
          </div>
        </div>
      </div>
    </Card.Content>
  </Card.Root>
{/if}

<!-- Action Buttons -->
<div class="flex gap-4 mt-6">
  <button 
    class="inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 border border-input bg-background hover:bg-accent hover:text-accent-foreground h-10 px-4 py-2"
    on:click={resetCalculator}
  >
    Reset Calculator
  </button>
  <button 
    class="inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 border border-input bg-background hover:bg-accent hover:text-accent-foreground h-10 px-4 py-2"
    on:click={() => { if (typeof window !== 'undefined') window.print(); }}
  >
    Print Report
  </button>
</div>